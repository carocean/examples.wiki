1.声明website graph
<pre>
package your.crop.examples.website;

import cj.studio.ecm.annotation.CjService;
//这个图可以上神经元也可以上netsite
@CjService(name = "cj.neuron.app",isExoteric=true)
public class MyWebGraph extends MyWebSiteGraph{

}
</pre>
2.java页面开发：
<pre>
package your.crop.examples.website.pages;

import org.jsoup.nodes.Document;

import cj.studio.ecm.annotation.CjService;
import cj.studio.ecm.frame.Circuit;
import cj.studio.ecm.frame.Frame;
import cj.studio.ecm.graph.CircuitException;
import cj.studio.ecm.graph.IPlug;
import cj.studio.ecm.net.web.page.Page;
import cj.studio.ecm.net.web.page.context.PageContext;

//import cj.studio.ecm.net.web.sink.WebSocketServerIndexPage;

@CjService(name = "/index.html")
public class HomePage extends Page {
	@Override
	public void doPage(Frame frame,Circuit circuit, IPlug plug, PageContext ctx)
			throws CircuitException {
		Document doc = ctx.html("/index.html", "utf-8");
		//演示为表单赋值
		doc.select(".a>ul>li[name]>input[name]").attr("value","小哈哈");
		doc.select(".a>ul>li[age]>input[name]").attr("value","4");
		circuit.content().writeBytes(doc.toString().getBytes());
	}
}
</pre>
3.用jss页面开发
<pre>
/*
 * 2016.0829
 * 作者：赵向彬
 * 说明：extends可以实现一种类型，此类型将可在java中通过调用服务提供器的.getServices(type)获取到。这样在java代码中直接使用接口间接的调用到jss实现
 * 注意使用extends的限制：
 * 1.jss必须实现该接口的方法，而且一定是导出方法，即声明为exports.method=function格式
 * 	isStronglyJss:true 表示该jss服务使用强jss类型对象，必须指定extends派生接口，这在以注入方式引用jss服务时非常有用，默认是弱类型，即返回ScriptObjectMirror类型
 * 2.filter使用它需要在assembly.json中开启过滤器模式，它用于拦截java服务的方法，即此机制实现了以jss代理java的功能
 * 
 * 缺陷：java8 nashorn 在jdk8 65u之后的版本存在缺陷65u正常
 * 描述：绑定域可见性缺陷，比如一个jss服务的imports域，在非函数代码中可以打印出来，在函数（如：exports.test=function())代码段内却报imports未定义异常。
 * ScriptContext.ENGINE_SCOPE
 * 老外分析：jdk8 102版也存在此问题，95版也存在
 * http://stackoverflow.com/questions/37611959/java-8-passing-a-function-through-bindings
 * <![jss:{
		scope:'runtime',
		extends:'',
		filter:{
	 	}
 	},
 	shit:{
 		name:"fuck"
 	}
 ]>
*/

//var imports = new JavaImporter(java.io, java.lang);
//with (imports) {  
//  var file = new File(__FILE__);  //查找我在哪里？
//  System.out.println('哪里: ' + file.getAbsolutePath());   //内容比较古怪
  // /path/to/my/script.js
//}
var FormData = Java.type('cj.studio.ecm.frame.FormData');
var String = Java.type('java.lang.String');
var WebUtil=Java.type('cj.studio.ecm.net.web.WebUtil');

exports.doPage = function(frame,circuit, plug, ctx) {
	print('Content-Type:'+frame.contentType());
	var data = frame.content().readFully();
	var params=WebUtil.parserParam(new String(data));
	print(params);
	
	var doc = ctx.html("/pages/response.html", "utf-8");
	//使用类似jquery的语法来为dom fu zhi，我操他妈哩个比的汉字，打字这么难。
	doc.select('.response>span[name]').html(params.name);
	doc.select('.response>span[age]').html(params.age);
	
	var session=frame.session();
	print('------会话实例：'+session);
	
	 print('------打印jss服务的导入属性和所在芯片信息---------');
	   print('module_name:' + imports.module_name);
	   print('module_home:' + imports.module_home);
	   print('module_ext:' + imports.module_extName);
	   print('module_pack:' + imports.module_package);
	   print('module_unzip:' + imports.module_unzip);
	   print('module_type:' + imports.module_type);
	   print('head jss scope:'+imports.head.jss.scope);
	   print('head shit name:'+imports.head.shit.name);
	   print('location:' + imports.locaction);
	   print('source:' + imports.source);
	   print('selectKey1:' + imports.selectKey1);
	   print('selectKey2:' + imports.selectKey2);
	   print('this is jss chip site ' + chip.site());
	   print('---------');
	   
	circuit.content().writeBytes(doc.toString().getBytes());
}
</pre>

4.在jss中调用其它服务

<pre>
/*
 * 2016.0829
 * 作者：赵向彬
 * 说明：extends可以实现一种类型，此类型将可在java中通过调用服务提供器的.getServices(type)获取到。这样在java代码中直接使用接口间接的调用到jss实现
 * 注意使用extends的限制：
 * 1.jss必须实现该接口的方法，而且一定是导出方法，即声明为exports.method=function格式
 * 	isStronglyJss:true 表示该jss服务使用强jss类型对象，必须指定extends派生接口，这在以注入方式引用jss服务时非常有用，默认是弱类型，即返回ScriptObjectMirror类型
 * 2.filter使用它需要在assembly.json中开启过滤器模式，它用于拦截java服务的方法，即此机制实现了以jss代理java的功能
 * 
 * <![jss:{
		scope:'runtime',
		extends:'',
		filter:{
	 	}
 	},
 	shit:{
 		name:"fuck"
 	}
 ]>
*/

//var imports = new JavaImporter(java.io, java.lang);
//with (imports) {  
//  var file = new File(__FILE__);  //查找我在哪里？
//  System.out.println('哪里: ' + file.getAbsolutePath());   //内容比较古怪
  // /path/to/my/script.js
//}
var FormData = Java.type('cj.studio.ecm.frame.FormData');
var String = Java.type('java.lang.String');
var WebUtil=Java.type('cj.studio.ecm.net.web.WebUtil');
var Gson =Java.type('cj.ultimate.gson2.com.google.gson.Gson');
var URLDecoder=Java.type('java.net.URLDecoder');
//本例测试java与jss服务互调
exports.doPage = function(frame,circuit, plug, ctx) {
	var site=plug.site();
	var testjssService=site.getService('$.cj.jss.test.TestJssService');
	testjssService.printEcho('这是在jsspage中调用TestJssService');
	var ss=site.getService('simpleService');
	ss.printEcho('这是让jss拦截java服务simpleService');
	
	var printEcho=site.getService('printEcho');
	printEcho.printEcho('这是调用java服务neuron，java服务的方法可以直接在jss中调用');
	circuit.content().writeBytes('<p>在控制台查看</p>'.getBytes());
}
</pre>
5.使用widget实现websocket通讯
<pre>
/*
 * 2016.0829
 * 作者：赵向彬
 * 说明：extends可以实现一种类型，此类型将可在java中通过调用服务提供器的.getServices(type)获取到。这样在java代码中直接使用接口间接的调用到jss实现
 * 注意使用extends的限制：
 * 1.jss必须实现该接口的方法，而且一定是导出方法，即声明为exports.method=function格式
 * 	isStronglyJss:true 表示该jss服务使用强jss类型对象，必须指定extends派生接口，这在以注入方式引用jss服务时非常有用，默认是弱类型，即返回ScriptObjectMirror类型
 * 2.filter使用它需要在assembly.json中开启过滤器模式，它用于拦截java服务的方法，即此机制实现了以jss代理java的功能
 * 
 * 缺陷：java8 nashorn 在jdk8 65u之后的版本存在缺陷65u正常
 * 描述：绑定域可见性缺陷，比如一个jss服务的imports域，在非函数代码中可以打印出来，在函数（如：exports.test=function())代码段内却报imports未定义异常。
 * ScriptContext.ENGINE_SCOPE
 * 老外分析：jdk8 102版也存在此问题，95版也存在
 * http://stackoverflow.com/questions/37611959/java-8-passing-a-function-through-bindings
 * <![jss:{
		scope:'runtime',
		extends:'',
		filter:{
	 	}
 	},
 	shit:{
 		name:"fuck"
 	}
 ]>
*/

//var imports = new JavaImporter(java.io, java.lang);
//with (imports) {  
//  var file = new File(__FILE__);  //查找我在哪里？
//  System.out.println('哪里: ' + file.getAbsolutePath());   //内容比较古怪
  // /path/to/my/script.js
//}
var FormData = Java.type('cj.studio.ecm.frame.FormData');
var String = Java.type('java.lang.String');
var WebUtil=Java.type('cj.studio.ecm.net.web.WebUtil');
var Gson =Java.type('cj.ultimate.gson2.com.google.gson.Gson');
var URLDecoder=Java.type('java.net.URLDecoder');
var Frame=Java.type('cj.studio.ecm.frame.Frame');

exports.doWidget=function(frame,circuit,plug,ctx){
	var text=ctx.resourceText('/2.txt');
	print('------'+circuit.contentType());
	//在assembly.properties中要求了返回类型：site.ws.responseFrameType=frame/bin
	var f=new Frame('back / ws/1.0');
	f.content().writeBytes(text.getBytes());
	circuit.content().writeBytes(f.toBytes());
}
</pre>
或者使用java widget实现
<pre>
以下是主动通讯
package your.crop.examples.website.widget;

import java.io.IOException;

import cj.studio.ecm.annotation.CjService;
import cj.studio.ecm.frame.Circuit;
import cj.studio.ecm.frame.Frame;
import cj.studio.ecm.graph.CircuitException;
import cj.studio.ecm.graph.IPlug;
import cj.studio.ecm.net.web.HttpCircuit;
import cj.studio.ecm.net.web.HttpFrame;
import cj.studio.ecm.net.web.widget.Widget;
import cj.studio.ecm.net.web.widget.context.WidgetContext;
@CjService(name="/read3")
public class MyWidget extends Widget {

	public MyWidget() {
		// TODO Auto-generated constructor stub
	}

	@Override
	protected void doWidget(Frame frame,Circuit circuit, IPlug plug, WidgetContext ctx)
			throws CircuitException {
		try {
			System.out.println("要回发的侦："+new String(frame.toBytes()));
			String text=ctx.resourceText("/3.txt");
			circuit.piggybacking(false);
			
//			HttpPin out=(HttpPin)plug.circuit().feedback("_output__WsSink");
//			HttpFrame hf=(HttpFrame)frame;
			
			Circuit c=new HttpCircuit("test/1.1 200 ok");
			c.attribute("select-id",circuit.attribute("select-id"));
			
			HttpFrame f=new HttpFrame(String.format("push / http/1.1"));
			frame.content().clear();
			f.content().writeBytes(text.getBytes());
			if(!circuit.isEmptyFeedback()){
				String[] a=circuit.enumFeedback();
				for(String k:a){
					circuit.feedback(k).doBack(f,c);
				}
			}
//			out.sendBySessionId(hf.session().id(), f, c);
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

	}

}
</pre>

7.部署到神经元
<pre>

CJdeMacBook-Pro:neuron-1.0 carocean$ sh neuron.sh 

0    [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/work/modules/neuron/sinks。
4    [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/work/modules/neuron/sinks。
650  [main] WARN  io.netty.channel.DefaultChannelId  - Failed to find the current process ID; using a random value: 8111
782  [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/plugins/cj.lns.chip.sns.neuron.plugin.basic/work/modules/plugins/broadcaster。
784  [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/plugins/cj.lns.chip.sns.neuron.plugin.basic/work/modules/plugins/broadcaster。
943  [main] INFO  cj.studio.ecm.script.JssServiceInstanceFactory  - 发现web芯片website-1.0.0.0，尝试解压
955  [main] INFO  cj.studio.ecm.script.JssServiceInstanceFactory  - 解压web芯片website-1.0.0.0，到：
/Users/carocean/studio/examples/network/neuron-1.0/apps/work/site
957  [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/apps/work/modules/test/your/crop/examples/website/jss。
958  [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/apps/work/site/jss/ws。
996  [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/apps/work/modules/test/your/crop/examples/website/jss。
1027 [main] INFO  cj.studio.ecm.script.JssModule  - 解压到jss模块目录,
	位置：/Users/carocean/studio/examples/network/neuron-1.0/apps/work/site/jss/http。
1311 [main] INFO  cj.studio.ecm.net.web.WebSiteGraph  - webSiteGraph[chipName:website]已初始化...
——————————————使用说明——————————————
       如不记得命令，可用man命令查询
__________________________________

 >app
  app >ls
    程序集：website
    	进程号：website
    	标识：3AD05D29-80AE-440B-AC52-C9D8150F9798
    	版本：1.0.0.0
    	公司：cj工作室
    	产品：your.crop.examples.website
    	说明：cj工作室出品，演示如何开发web应用
    	Graph：
    		接受协议：HTTP/1.1
    		输入端子：
    			端子：input	导线
    				连接到的服务器：
    					httpSite	
    		输出端子：
    			端子：output	导线
    				连接到的服务器：
    					httpSite
    				连接到的群簇：
    					-

    默认应用是：无
  app >bye
 >sc
  sc >ls

------------服务器信息－－－－－－－－－
    	服务名:httpSite
    	地址:localhost
    	端口:9999
    	协议:http
    	状态:listening
    	属性:
    		bossThreadCount:1
    		heartbeatInterval:1000
    		workThreadCount:0

    	------------------------
  sc >
</pre>

8.最后输入：
http://localhost:9999/website 测试
