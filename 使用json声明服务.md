1.java文件MyJsonService.java
<pre>
package your.crop.examples.chip2.json;

import java.util.List;
import java.util.Map;

import cj.studio.ecm.IServiceSite;
import cj.studio.ecm.adapter.IActuator;
import cj.studio.ecm.adapter.IAdaptable;

public class MyJsonService implements IJsonService {
	private Object byBridge;
	private Object deptment;
	IServiceSite site;
	List<Object> list;
	Map<String,Object> map;
	Object iocByMyValueParser;
	Object byMethod2;
	Object byMethod1;
	public MyJsonService() {
		// TODO Auto-generated constructor stub
	}
	public MyJsonService(int t,IMyJsonBridge b) {
		System.out.println("----这是json service构造:"+t+"  "+b);
	}
	public void test() {
		IAdaptable a = (IAdaptable) deptment;
		IActuator act = a.getAdapter(IActuator.class);
		Object result = act.exeCommand("getUserId", "我吊");
		System.out.println("deptment.getUserId.." + result);
		System.out.println("----"+byBridge+" 这是演示json服务调用桥服务");
		Object obj=newService();
		System.out.println(obj);
	}

	public static IMyJsonBridge newService() {
		return new MyJsonBridge();
	}

	/* (non-Javadoc)
	 * @see your.crop.examples.chip2.json.IJsonService#newService(java.lang.String)
	 */
	@Override
	public Object newService(String tt) {
		return new MyJsonBridge();
	}

}
</pre>
2. MyJsonService.json文件放在同一目录下：

<pre>
//默认:isExoteric=false
{
	"description": "本服务用于XXX，作者",
	"serviceId": "myJsonService",
	"class": "",
	"scope": "singleon",
	"constructor":"newJsonService",
	"bridge": {
		"aspects": "",
		"isValid": "false"
	},
	"properties": [
		{
			"name": "deptment",
			"refByName": "deptment"
		},
		{
			"name": "byBridge",
			"refByName": "myJsonBridge",
			"refByBridge": {
				"useBridge": "auto",
				"joinpoint": {
					"aspects": "+myAspect3"
				}
			},
			"invertInjection":"true"
		},
		{
			"name":"list",
			"parser":"cj.jsonList",
			"value":["333","$.myAnnoService"]
		},
		{
			"name":"map",
			"parser":"cj.jsonMap",
			"value":{"age1":"333","myObject":"$.myAnnoService"}
		},
		{
			"name":"iocByMyValueParser",
			"parser":"my.objectParser",
			"value":"new your.crop.examples.chip2.xml.ShowCreateObjectByValueParser();"
		},
		{
			"name":"site",
			"serviceSite":"true"
		},{
			"name":"byMethod2",
			"refByMethod":"newService2"
		},{
			"name":"byMethod1",
			"refByMethod":"newService"
		}
	],
	"methods": [
		{
    		"alias":"newJsonService",
    		"bind":"<init>",
    		"argTypes":"int,your.crop.examples.chip2.json.IMyJsonBridge",
    		"args":[
                {
                    "value":"6666"
               	},
                {
                	"ref":"myJsonBridge"
               	}
           	]
    	},{
    		"alias":"newService",
    		"bind":"newService",
    		"argTypes":"",
    		"args":[
           	],
           	"result":{
           		"byDefinitionId":"",
           		"byDefinitionType":""
           	}
    	},{
    		"alias":"newService2",
    		"bind":"newService",
    		"argTypes":"java.lang.String",
    		"args":[
    			{"value":"kiviv"}
           	],
           	"result":{
           		"byDefinitionId":"myJsonBridge",
           		"byDefinitionType":""
           	}
    	},{
    		"alias":"newService",
    		"bind":"newService",
    		"argTypes":"",
    		"result":{
           		"byDefinitionId":"",
           		"byDefinitionType":""
           	},
    		"args":[
           	]
    	}
	]
}

</pre>