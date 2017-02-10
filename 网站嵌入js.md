/* 说明：用于“去哪儿”网刷票。 声明：刷新频率不要太高，否则会出现验证码，也避免给“去哪儿”网服务器造成大的压力。用于方便购票和技术交流，不可用于商业用途。 */

// ==UserScript== // @name “去哪儿”网机票助手 // @namespace // @description 刷新频率不要太高，否则会出现验证码 // @include ://flight.qunar.com/site/oneway_list.htm

// ==/UserScript== //初次启动设置折数 cut = sessionStorage.getItem('cut'); if (cut == null) { cut = prompt('输入期望折数','4.0'); if (cut == null) { //如果未输入则默认使用4折 cut = 4; } sessionStorage.setItem('cut',cut); }

//初次启动设置刷新周期 interval = sessionStorage.getItem('interval'); if (interval == null) { interval = prompt('输入刷新周期（秒），最小为7秒，否则会出现验证码。','60'); if (interval == null) { //如果未输入则默认使用60秒 interval = 60000; } else { if (parseFloat(interval) < 7) interval = 7; interval = interval * 1000; } sessionStorage.setItem('interval',interval); }

//获取历史最低折数 lowest = sessionStorage.getItem('lowest'); if (lowest == null) { lowest = 10; } var info = document.createTextNode(); info.textContent = '历史最低：' + lowest + '折'; document.body.insertBefore(info,document.body.firstChild);

refreshTimes = sessionStorage.getItem('times'); if (refreshTimes == null) refreshTimes = 0; document.title = '第' + (++refreshTimes) + '次 | ' + cut + '折'; sessionStorage.setItem('times',refreshTimes);

//检查机票 var checkTickets = function(){ //最低价排序 var sortLink = document.getElementById('btnPriceOrderArror'); sortLink.click(); //获取最低价机票的折数 var priceCut = document.getElementById('hdivResultPanel').childNodes[0].getElementsByClassName('f_tha');//[0].innerHTML; if (priceCut.length == 0) { priceCut = document.getElementById('hdivResultPanel').childNodes[0].getElementsByClassName('a_low_dsc')[0].innerHTML; priceCut = priceCut.substring(0, priceCut.length - 1); } else { priceCut = priceCut[0].innerHTML; } document.title = document.title + '/' + priceCut + '折';

//更新历史最低
if (parseFloat(priceCut) < parseFloat(lowest)) {
    sessionStorage.setItem('lowest',priceCut);
}
//如果满足要求就显示提示并取消刷新
if(parseFloat(priceCut) <= parseFloat(cut)) {
    if (window.webkitNotifications) {
        //播放提示音频
        audio = new Audio("http://down.159.com/bells/user/2011/11/24/jiker2011104125338843.ogg");
        audio.loop = true;
        audio.play();

        //发送桌面通知
        if (window.webkitNotifications.checkPermission() == 0) {
            var dt = new Date();
            var notification_test = window.webkitNotifications.createNotification("http://source.qunar.com/site/images/ico/favicon2.ico", '订票提醒', '有' + priceCut + '折票了！！ ' + dt.getHours() + ':' + dt.getMinutes() + ':' + dt.getSeconds());
            notification_test.replaceId = 'Meteoric';
            notification_test.display = function() {};
            notification_test.onerror = function() {};
            notification_test.onclose = function() {};
            notification_test.onclick = function() {};
            notification_test.show();
            clearInterval(timmer);
        } else {
            window.webkitNotifications.requestPermission(checkTickets);
            dt = new Date();
            alert('有' + priceCut + '折票了！！ ' + dt.getHours() + ':' + dt.getMinutes() + ':' + dt.getSeconds());
        }
    } 
//否则等待一段时间继续刷新
} else {
    setTimeout(refresh, interval - 7000);
}
}

var refresh = function() { var obj=document.getElementsByClassName('btn_search')[1]; obj.click(); }

//第一次检查，通常7秒qunar完成了机票的异步加载 setTimeout(checkTickets, 7000); //防止之前的检查因为数据加载未完成造成停止 var timmer = setInterval(checkTickets, interval);