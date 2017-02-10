dubbo-rpc请求处理流程 client端 时间 2016-04-07 01:34:19 jmatrix 原文 http://www.jmatrix.org/day/1118.html 主题 Dubbo 获取reference对象

假设我们采用Spring配置，那么我们使用的是ReferenceBean，从ReferenceBean继承自FactoryBean我们知道对于这么一个reference配置：

当引用这个bean时，是通过ReferenceBean的getObject()方法。它的实现很简单，直接调ReferenceConfig的get()方法，其实现如下：

public synchronized T get() { if (destroyed){ throw new IllegalStateException( "Already destroyed!"); } if (ref == null) { init(); } return ref; } init以后，直接返回请求的ref。 init主要处理我们配置的interface，group等等，比较繁琐，不冗述。完成这些参数的获取之后便调用createProxy获取代理对象：

private T createProxy(Map map) { URL tmpUrl = new URL( "temp", "localhost", 0, map); final boolean isJvmRefer; if (isInjvm() == null) { if ( url != null && url.length() > 0) { //指定URL的情况下，不做本地引用 isJvmRefer = false; } else if (InjvmProtocol.getInjvmProtocol().isInjvmRefer(tmpUrl)) { //默认情况下如果本地有服务暴露，则引用本地服务. isJvmRefer = true; } else { isJvmRefer = false; } } else { isJvmRefer = isInjvm().booleanValue(); }

        if (isJvmRefer) {
            URL url = new URL(Constants. LOCAL_PROTOCOL, NetUtils.LOCALHOST, 0, interfaceClass.getName()).addParameters(map);
             invoker = refprotocol.refer( interfaceClass, url);
        if ( logger.isInfoEnabled()) {
            logger.info( "Using injvm service " + interfaceClass.getName());
        }
       } else {
        if ( url != null && url.length() > 0) { // 用户指定URL，指定的URL可能是对点对直连地址，也可能是注册中心URL
            String[] us = Constants.SEMICOLON_SPLIT_PATTERN .split(url );
            if (us != null && us. length > 0) {
                for (String u : us) {
                    URL url = URL. valueOf(u);
                    if (url.getPath() == null || url.getPath().length() == 0) {
                        url = url.setPath( interfaceName);
                    }
                    if (Constants.REGISTRY_PROTOCOL .equals(url.getProtocol())) {
                        urls.add(url.addParameterAndEncoded(Constants. REFER_KEY, StringUtils.toQueryString(map)));
                    } else {
                        urls.add( ClusterUtils.mergeUrl(url, map));
                    }
                }
            }
        } else { // 通过注册中心配置拼装URL
            List<URL> us = loadRegistries( false);
             if (us != null && us.size() > 0) {
                  for (URL u : us) {
                     URL monitorUrl = loadMonitor(u);
                    if (monitorUrl != null) {
                        map.put(Constants. MONITOR_KEY, URL.encode(monitorUrl.toFullString()));
                    }
                     urls.add(u.addParameterAndEncoded(Constants. REFER_KEY, StringUtils.toQueryString(map)));
                }
            }
             if ( urls == null || urls.size() == 0) {
                throw new IllegalStateException( "No such any registry to reference " + interfaceName  + " on the consumer " + NetUtils.getLocalHost() + " use dubbo version " + Version.getVersion() + ", please config <dubbo:registry address=\"...\" /> to your spring config.");
            }
        }

        if ( urls.size() == 1) {
            invoker = refprotocol.refer( interfaceClass, urls.get(0));
        } else {
            List<Invoker<?>> invokers = new ArrayList<Invoker<?>>();
            URL registryURL = null;
            for (URL url : urls) {
                invokers.add(refprotocol.refer(interfaceClass , url));
                if (Constants.REGISTRY_PROTOCOL .equals(url.getProtocol())) {
                    registryURL = url; // 用了最后一个registry url
                }
            }
            if (registryURL != null) { // 有 注册中心协议的URL
                // 对有注册中心的Cluster 只用 AvailableCluster
                URL u = registryURL.addParameter(Constants.CLUSTER_KEY , AvailableCluster.NAME);
                invoker = cluster.join( new StaticDirectory(u, invokers));
            }  else { // 不是 注册中心的URL
                invoker = cluster.join( new StaticDirectory(invokers));
            }
        }
    }

    Boolean c = check;
    if (c == null && consumer != null) {
        c = consumer.isCheck();
    }
    if (c == null) {
        c = true; // default true
    }
    if (c && ! invoker.isAvailable()) {
        throw new IllegalStateException( "Failed to check the status of the service " + interfaceName + ". No provider available for the service " + (group == null ? "" : group + "/") + interfaceName + (version == null ? "" : ":" + version) + " from the url " + invoker.getUrl() + " to the consumer " + NetUtils.getLocalHost() + " use dubbo version " + Version.getVersion());
    }
    if (logger.isInfoEnabled()) {
        logger.info( "Refer dubbo service " + interfaceClass.getName() + " from url " + invoker .getUrl());
    }
    // 创建服务代理
    return (T) proxyFactory.getProxy( invoker);
} 这个函数的实现其实在之前有啰嗦过，dubbo会先判断这个服务是否本地服务（也即在同一个JVM中），是则采用服务短路，直接调用本地接口，不用再走远程调用。不是的话则要创建远程调用的Invoker了。首先需要先获取url，用户指定了则直接使用，否则走注册中心获取，最后还要根据url的数量来决定是通过protocol的refer()函数来获取invoker，还是通过集群cluster的join来获取invoker。得到了Invoker之后通过ProxyFactory即可创建invoker的代理对象，创建代理的方式有JDK API和jassit。

目前为止，了解了Reference的创建过程，但是并没有看到dubbo是如何建立远程连接？如何进行RPC调用？

不急，先看看当我们在得到的reference对象上调用某个服务时，会发生什么事情？因为得到的reference是一个Proxy代理对象，所以看到其InvocationHandler实现：

public Object invoke(Object proxy, Method method, Object[] args) throws Throwable { String methodName = method.getName(); Class<?>[] parameterTypes = method.getParameterTypes(); if (method.getDeclaringClass() == Object. class) { return method.invoke( invoker, args); } if ("toString".equals( methodName) && parameterTypes.length == 0) { return invoker.toString(); } if ("hashCode".equals( methodName) && parameterTypes.length == 0) { return invoker.hashCode(); } if ("equals".equals(methodName ) && parameterTypes.length == 1) { return invoker.equals(args[0]); } return invoker.invoke(new RpcInvocation(method, args)).recreate(); } 显然，调用任何服务接口都会走到Invoker的invoke方法，并且会借助RpcInvocation将服务方法和参数给到Invoker。

以Dubbo协议的Invoker实现DubboInvoker为例，因为invoker()方法主要是进行上下文的初始化，所以直接看到doInvoker方法：

protected Result doInvoke(final Invocation invocation) throws Throwable { RpcInvocation inv = (RpcInvocation) invocation; final String methodName = RpcUtils.getMethodName(invocation); inv.setAttachment(Constants. PATH_KEY, getUrl().getPath()); inv.setAttachment(Constants. VERSION_KEY, version);

    ExchangeClient currentClient;
    if (clients.length == 1) {
        currentClient = clients[0];
    } else {
        currentClient = clients[ index.getAndIncrement() % clients. length];
    }
    try {
        boolean isAsync = RpcUtils. isAsync(getUrl(), invocation);
        boolean isOneway = RpcUtils. isOneway(getUrl(), invocation);
        int timeout = getUrl().getMethodParameter(methodName, Constants.TIMEOUT_KEY,Constants.DEFAULT_TIMEOUT );
        if (isOneway) {
             boolean isSent = getUrl().getMethodParameter(methodName, Constants.SENT_KEY, false);
            currentClient.send(inv, isSent);
            RpcContext. getContext().setFuture(null);
            return new RpcResult();
        } else if (isAsync) {
            ResponseFuture future = currentClient.request(inv, timeout) ;
            RpcContext. getContext().setFuture(new FutureAdapter<Object>(future));
            return new RpcResult();
        } else {
            RpcContext. getContext().setFuture(null);
            return (Result) currentClient.request(inv, timeout).get();
        }
    } catch (TimeoutException e) {
        throw new RpcException(RpcException.TIMEOUT_EXCEPTION , "Invoke remote method timeout. method: " + invocation.getMethodName() + ", provider: " + getUrl() + ", cause: " + e.getMessage(), e);
    } catch (RemotingException e) {
        throw new RpcException(RpcException.NETWORK_EXCEPTION , "Failed to invoke remote method: " + invocation.getMethodName() + ", provider: " + getUrl() + ", cause: " + e.getMessage(), e);
    }
}
到了这里终于看到了负责处理远程连接请求的对象ExchangeClient，根据是否需要返回结果，这里分别调用了ExchangeClient的send及request方法进行远程调用。

现在我们知道了dubbo何时发生了进行远程调用，那么ExchangeClient是哪里来的？

回想前面reference的获取过程中，在得到了URL以后是通过Protocol的refer来获取Invoker对象的，一样的，看看DubboProtocol的实现：

public Invoker refer(Class serviceType, URL url) throws RpcException { // create rpc invoker. DubboInvoker invoker = new DubboInvoker(serviceType, url, getClients( url), invokers); invokers.add( invoker); return invoker ; } 可以看到创建DubboInvoker的时候，通过getClients得到ExchangeClient。

private ExchangeClient[] getClients(URL url ){ //是否共享连接 boolean service_share_connect = false; int connections = url.getParameter(Constants.CONNECTIONS_KEY, 0); //如果connections不配置，则共享连接，否则每服务每连接 if (connections == 0){ service_share_connect = true ; connections = 1; }

    ExchangeClient[] clients = new ExchangeClient[connections ];
    for (int i = 0; i < clients .length ; i ++) {
        if (service_share_connect ){
            clients[ i] = getSharedClient( url);
        } else {
            clients[ i] = initClient( url);
        }
    }
    return clients ;
} 如果配置没有配置连接数，则默认只创建一个ExchangeClient，并且服务共享连接。

private ExchangeClient getSharedClient(URL url){ String key = url.getAddress(); ReferenceCountExchangeClient client = referenceClientMap.get(key ); if ( client != null ){ if ( !client .isClosed()){ client.incrementAndGetCount(); return client ; } else { referenceClientMap.remove(key ); } } ExchangeClient exchagneclient = initClient(url );

    client = new ReferenceCountExchangeClient(exchagneclient , ghostClientMap);
    referenceClientMap.put(key , client );
    ghostClientMap.remove(key );
    return client ;
}
共享服务连接则需要先判断连接是否已经存在，存在则计数加1，并返回次连接，否则需要创建一个新的ExchangeClient并初始化，以用于连接服务。

/** * 创建新连接. */ private ExchangeClient initClient(URL url) {

    .......//省略

    ExchangeClient client ;
    try {
        //设置连接应该是lazy的
        if (url.getParameter(Constants.LAZY_CONNECT_KEY, false)){
            client = new LazyConnectExchangeClient(url ,requestHandler );
        } else {
            client = Exchangers.connect(url ,requestHandler);
        }
    } catch (RemotingException e ) {
       ......
    }
    return client ;
}
根据是否延迟创建连接，决定是创建一个LazyConnectExchangeClient，还是直接通过Exchanges的connect得到client。

如果未说明，本Blog中文章皆为原创文章，请尊重他人劳动，转载请注明：转载自jmatrix

本文链接地址: dubbo-rpc请求处理流程 client端