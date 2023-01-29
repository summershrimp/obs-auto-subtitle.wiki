1. Create a new project in https://script.google.com // 在Google Script中创建新项目

![image](https://user-images.githubusercontent.com/10265470/215323303-d0567a0f-9e75-4df7-94fc-5353d66f8d8d.png)

2. Edit default Code.gs files content to following codes and save // 将默认的Code.gs文件内容修改为如下代码并保存

```
function doGet(e) {
	const params = e.parameter
	var translatedText = LanguageApp.translate(params.content, params.from, params.to);
	const output = ContentService.createTextOutput();
	output.setMimeType(ContentService.MimeType.JSON);
	output.setContent(JSON.stringify({"result": translatedText}));
	return output;
}
```
![image](https://user-images.githubusercontent.com/10265470/215323372-f50d8707-33ea-4963-9618-9ef5861eddbb.png)

3. Click Deploy - New Deployment and deploy the code as a web app and anyone can access // 点击 Deploy - New Deployment 并将代码部署为 web app 并且任何人可访问

![image](https://user-images.githubusercontent.com/10265470/215323420-97716ead-bf38-4291-8177-f6cbc8427de3.png)

4. Copy Deployment ID to the plugin // 将 Deployment ID 复制到翻译插件

![image](https://user-images.githubusercontent.com/10265470/215323484-fc65750d-180e-4f22-85cd-ef70573f9ab3.png)

5. If you forget your Deployment ID, you can find it on Deploy - Manage Deployment // 如果你忘记了 Deployment ID ，可以从 Deploy - Manage Deployment 中查找
