# ContentBridge CN 发布工作台

这是一个面向中国内容创作者的多平台发布 Demo。用户输入一份原始内容后，系统会生成适配微信公众号、知乎、B 站、小红书的发布稿，并支持通过浏览器扩展复用当前登录态，把草稿填入对应平台的官方创作后台。

## 提交内容

- Demo 视频：B 站链接
- 项目源码包：`china-content-publisher-source.zip`
- 浏览器插件安装包：`contentbridge-chrome-extension.zip`
- 插件安装说明：`PLUGIN_INSTALLATION.md`
- Demo 讲解稿：`DEMO_SCRIPT.md`

## 作品亮点

- 一份原稿生成四个平台版本
- 素材链路改为“用户上传优先”
- 首张图片直接作为封面
- 视频直接使用用户上传原文件
- 正文只保留最终可发布内容，不再混入建议性话术
- 浏览器扩展可复用当前登录态填充官方创作页面

## 如何查看 Demo

1. 直接打开 B 站演示链接：
   `https://www.bilibili.com/video/BV1qcVQ66EGg?vd_source=72091ba378f48b1f6971e0cfe3b3d043`
2. 如需本地复核，可结合源码包内说明自行运行项目

## 如何查看源码

1. 下载 `china-content-publisher-source.zip`
2. 解压后进入项目目录
3. 按照压缩包内 `README.md` 运行项目

## 如何安装插件

1. 下载 `contentbridge-chrome-extension.zip`
2. 解压压缩包
3. 打开 Edge 的 `edge://extensions/` 或 Chrome 的 `chrome://extensions/`
4. 打开“开发者模式”
5. 选择“加载已解压的扩展程序”
6. 选择解压后的 `contentbridge-extension` 文件夹

详细步骤见 `PLUGIN_INSTALLATION.md`。

## 本地运行命令

```powershell
npm.cmd install
npm.cmd run local
```

本地地址：

```text
http://127.0.0.1:3030
```

## 说明

由于当前提交采用网页紧急上传方式，为了在截止前稳定公开仓库，本仓库顶层直接提供了源码压缩包、插件安装包和安装说明。压缩包内包含完整源码、详细 README、插件源码目录、安装说明和验收说明。
