#### 基本概念：  
Ajax的全称：Asynchronous Javascript and XML(异步的javascript和xml)，是一种在无需重新加载整个页面的情况下能够更新部分网页的技术.   
Ajax不是编程语言，是一种在无需重新加载整个网页的情况下，能够更新部分网页的技术。    

**Ajax主要使用 XMLHttpRequest 对象实现数据更新。**    
```
var request;
if(window.XMLHttpRequest){
	request = new XMLHttpRequest();
}else{
	request = new ActiveXObject('Microsoft.XMLHTTP'); //IE6, IE5
}
```

###HTTP协议的相关内容
```
1.HTTP是计算机通过网络进行通信的规则
2.HTTP是一种无状态的协议(不建立持久的连接，服务端不保留连接的相关信息,浏览器发出请求和服务器返回响应是一个没有记忆的过程)
3.一个完整的【HTTP请求】过程有7个步骤：
1>建立TCP连接
2>Web浏览器向Web服务器发送请求命令
3>Web浏览器发送请求头信息
4>Web服务器应答
5>Web服务器发送应答头信息
6>Web服务器向浏览器发送数据
7>Web服务器关闭TCP连接
```
```
http请求：
1.HTTP请求的方法或动作，post或get
2.正在请求的URL
3.请求头，包含一些客户端环境信息，身份验证信息等
4.请求体(请求正文)，包含要发送的一些字符串信息,表单信息等等
//请求头和请求体之间有一个空行，表面请求头已经结束
GET:一般用于信息的获取，使用URL传递参数，对发送信息的数量也有限制，一般在2000字符！默认方式，一般用于查询、获取操作,不是很安全，任何人可见，信息都显示在URL中
POST：一般用于修改服务器上的资源，对所发送的数量无限制。一般用于发送表单数据，新建，修改，删除等操作，要安全一些，不在URL中显示，对其他人不显示。
【幂等】:一个操作任意多次执行所产生的影响均与一次执行的影响相同。GET请求就是一种幂等操作。
```
```
【HTTP响应】一般由3部分组成：
①一个数字或文字组成的状态码，用来显示请求是成功还是失败
②响应头，和请求头一样包含许多有用信息，如服务器类型、日期时间、内容类型和长度等
③响应体，即响应正文//响应头和响应体之间有空行

【HTTP状态码】
1XX：信息类，表示收到Web浏览器请求，正在进一步处理中
2XX:成功，表示用户请求被正确接收
3XX:重定向，表示请求没有成功，客户必须采取进一步动作
4XX:客户端错误，表示客户端提交的请求有错误，例如：404 NOT Found,意味着请求中所引用的文档不存在
5XX:服务器错误，表示服务器不能完成对请求的处理，如：500
```

## XMLHttpRequest发送请求：  
###两个方法：
```
open(method,url,async)
method：规定HTTP发送请求的方式是get还是post,不区分大小写，一般来说用大写
url：请求地址(相对地址或绝对地址)
async:同步/异步(false/true)，默认是异步也就是true，可以不用填写

send(string):发送到服务器（该参数可以填或者不填-----get方法不填或填null，post:一般要填）

例如：
request.open("POST","create.php",true);
request.setRequestHeader("Content-type","application/x-www-form-urlencoded ")//用于post，设置HTTP头信息--一定要写在open()和send()之间
request.send("name=xxxx&set=xxx");
```   
    
#### XMLHttpRequest发送请求： 

```
* responseText:获得字符串形式的响应数据
* responseXML：获得XML形式的响应数据（比较少）
* status和statusText:以数字和文本形式返回HTTP状态码 
* getAllResponseHeader()：获取所有的响应报头
* getResponseHeader()：查询响应中的某个字段的值

readyState属性的变化代表服务器响应的变化
0：请求未初始化，open还没有调用
1：服务器连接已建立，open已经调用了
2：请求已接收，也就是接收到头信息了
3：请求处理中，也就是接收到了响应主体
4：请求已完成，且响应已就绪，也就是响应完成了

var request = new XMLHttpRequest() //建立XHR对象
request.open("GET","get.php",true); //用get方法异步打开get.php
request.send(); //发送请求头信息
request.onreadystatechange=function(){
if(request.readState===4&&request.status===200){
//做一些事情 request.responseText;
}
}

通过onreadystatechange事件 ，对readyState属性进行监听即对服务器的响应进行监听，
readyState===4响应完成；
status===200，请求成功

建立异步请求的过程4个步骤：
a:new一个XHR对象
b:调用open方法
c:send一些数据
d:对过程进行监听，来知道服务器是不是正确地做出了响应，接着可以做一些事情
（监听readyState,响应成功可以做一些事情，比如获取服务器响应的内容在页面上做一些呈现）
```   
    
##举例：
```
var btn1=document.getElementById("search");

btn1.onclick=function(){
	//发送查询请求并处理
	var request = new XMLHttpRequest();
	request.open("GET","http://localhost/ajaxdemo/server.php?number=" + document.getElementById("keyword").value);
	request.send();
	request.onreadystatechange=function(){
		if(request.readyState===4){
			if(request.status===200){
				document.getElementById("search-result").innerHTML=request.responseText;

			}else {document.getElementById("search-result").innerHTML="出现错误"+request.status;

				}
		}
	}
}

var btn2=document.getElementById("save");
btn2.onclick=function(){
	//发送修改请求
	var request = new XMLHttpRequest();
	request.open("POST","http://localhost/ajaxdemo/server.php");
	var data="name="+document.getElementById("staffname").value+
	"&number="+document.getElementById("staffnumber").value+
	"&sex="+document.getElementById("staffsex").value+
	"&job="+document.getElementById("staffjob").value;
	request.setRequestHeader("Content-Type","application/x-www-form-urlencoded");//在open和send中间
	request.send(data);
	request.onreadystatechange=function(){
		if(request.readyState===4){
			if(request.status===200){
				document.getElementById("create-result").innerHTML=request.responseText;

			}else {alert("发生错误："+request.status);}
		}
	}
}
```

## json格式：(主要是JSON.parse()方法，不要用eval() )
```
var btn1=document.getElementById("search");

btn1.onclick=function(){
	//发送查询请求并处理
	var request = new XMLHttpRequest();
	request.open("GET","http://localhost/ajaxdemo/serverjson.php?number=" + document.getElementById("keyword").value);
	request.send();
	request.onreadystatechange=function(){
		if(request.readyState===4){
			if(request.status===200){
				var data=JSON.parse(request.responseText);
				if(data.success){
				document.getElementById("search-result").innerHTML=data.msg;
			}

			else document.getElementById("search-result").innerHTML="出现错误:"+data.msg;
				
		}
	}
}}


var btn2=document.getElementById("save");
btn2.onclick=function(){
	//发送修改请求
	var request = new XMLHttpRequest();
	request.open("POST","http://localhost/ajaxdemo/serverjson.php");
	var data="name="+document.getElementById("staffname").value+
	"&number="+document.getElementById("staffnumber").value+
	"&sex="+document.getElementById("staffsex").value+
	"&job="+document.getElementById("staffjob").value;
	request.setRequestHeader("Content-Type","application/x-www-form-urlencoded");//在open和send中间
	request.send(data);
	request.onreadystatechange=function(){
		if(request.readyState===4){
			if(request.status===200){
				var data = JSON.parse(request.responseText);
				if(data.success){
				document.getElementById("create-result").innerHTML=data.msg;}

			else document.getElementById("create-result").innerHTML="出现错误:"+data.msg;
		}
	}
}}
```   
   
## jQUERY:
```
$(document).ready(function(){
	$('#search').click(function(){
		$.ajax({
			type:'get',
			url:'serverjson.php?number=' + $('#keyword').val(),
			datatype:'json',
			success:function(data){
				if(data.success){
					$('#result').html(data.msg);
				}else{
					$('#result').html('发生错误：'+ data.msg);
				}
			},
			error:function(jqXHR){
				alert('发生错误:'+jqXHR.status);
			}
		})
	})
	$('#save').click(function(){
		$.ajax({
			type:'post',
			url:'serverjson.php',
			datatype:'json',
			data:{
				name:$('#staffName').val(),
				number:$('#staffNumber').val(),
				sex:$('select').eq(0).val(),
				job:$('#staffJob').val()
			},
			success:function(data){
				if(data.success){
					$('#createresult').html(data.msg);
				}else{
					$('#createresult').html('发生错误：'+ data.msg);
				}
			},
			error:function(jqXHR){
				alert('发生错误:'+jqXHR.status);
			}
		})
	})
});
```
