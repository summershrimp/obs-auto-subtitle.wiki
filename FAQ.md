## Q1: 如何安装obs-auto-subtitle
> Windows用户

在[Release页面](https://github.com/summershrimp/obs-auto-subtitle/releases)下载最新的`obs-auto-subtitle-x.x.x-Windows-Installer.exe`文件，并运行。安装过程中请勿随意修改插件的安装路径，通常来说，安装器会自动识别obs-studio的安装路径。如果你的obs-studio是绿色版或者你清晰的知道你每一步都在做什么，请将安装路径指定为与obs的安装路径一致。

> MacOS用户

在[Release页面](https://github.com/summershrimp/obs-auto-subtitle/releases)下载最新的`obs-auto-subtitle-x.x.x-macOS-Unsigned.pkg`文件，并运行后安装。安装包未经签名，可能需要手动到安全中心中允许运行。
（不要问为什么不签名，问就请赞助我10年的MacOS开发者保护费

> Linux用户

既然是Linux用户，不如试试自己编译安装吧

## Q2: 安装后仍然找不到自动字幕滤镜
1. 请确认插件是否未被成功加载：打开OBS的日志（帮助-日志-查看当前日志），翻到最上面，查找是否有如下信息。
    ```
    Loaded Modules:
        .......
        obs-auto-subtitle.xxx
        .......
    ```
    如果没有的话请先阅读Q1，卸载插件后重装并确认路径正确。如果还不行请加QQ群反馈或新建Issue反馈。

2. 请确认你是不是在给音频通道添加滤镜：很多人都是在添加完文本源后给文本源添加滤镜，但这是错误的。obs-auto-subtitle的原理就是通过在音频通道中添加滤镜来截获音频流，并转发给云识别服务。因此，添加滤镜是给音频通道添加，给文本源或其他纯视频源添加滤镜并不符合逻辑。

## Q3: 讯飞语音识别接口提示no licence|illegal xxx错误
请确保你的讯飞云账户已经通过**实名认证**超过12小时，并且在**实时语音转写**服务中拥有足够的配额，并且插件配置中填写的是**实时语音转写**服务的相关鉴权参数。讯飞的语音识别接口在处理并发连接时有时并不能及时确认上一个链接已中断，请购买超过通道数+1的并发配额，或手工尝试重连（修改参数可以触发重连）

## Q4: 阿里云语音识别接口提示403 Fobbidden
请确保阿里云**实时语音转写**中拥有足够的配额，并且插件配置中填写的是**实时语音转写**服务的相关鉴权参数，并且AccessToken是最新生成的。阿里云的AccessToken会在生成24小时后过期。

## Q5: 能不能添加 XXXX 功能
这是我的业余兴趣项目，而且是开源的，功能新增的时效性会比较随缘。有编程能里的话欢迎自己实现你需要的功能并且提交Pull Request给我~ 配置编译环境的方法请参考项目的CI配置文件[azure-pipeline.yml](https://github.com/summershrimp/obs-auto-subtitle/blob/master/azure-pipelines.yml)。
