## Android融合库FAQ
**1. Windows平台使用Demo遇到的问题**   

仓库主要有两个目录：
- KSYLiveDemo: 融合库Demo
- libs: 融合库提供的[armv7a/arm64/x86]的动态库和jar包

其中，KSYLiveDemo/libksylive/libs 这个目录是软连接到**仓库下的libs目录**，在Windows系统识别不了该软链接，
请在KSYLiveDemo/libksylive目录下新建文件夹`libs`, 将仓库下的libs目录中SDK拷贝至新建的libs目录即可