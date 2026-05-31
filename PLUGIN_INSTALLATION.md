# ContentBridge CN 插件安装说明

`ContentBridge CN Publisher` 是本项目的可选浏览器扩展，用于复用当前浏览器登录态，打开对应平台的官方创作后台并尽量填入草稿内容。

如果不安装插件，项目仍然可以完成内容生成、本地预览、模拟发布和交接包展示。

## 安装包位置

```text
release/contentbridge-chrome-extension.zip
```

## 源码目录

```text
extension/contentbridge-extension
```

## 支持的浏览器

- Microsoft Edge
- Google Chrome

## 安装前准备

1. 先启动本地项目
2. 保持工作台可以访问
3. 再安装插件

启动命令：

```powershell
cd D:\charm\test\china-content-publisher
npm.cmd install
npm.cmd run local
```

工作台地址：

```text
http://127.0.0.1:3030
```

## Edge 安装步骤

1. 解压 `release/contentbridge-chrome-extension.zip`
2. 打开 `edge://extensions/`
3. 打开右上角“开发者模式”
4. 点击“加载已解压的扩展”
5. 选择解压后的 `contentbridge-extension` 文件夹
6. 安装成功后可看到扩展名称 `ContentBridge CN Publisher`

## Chrome 安装步骤

1. 解压 `release/contentbridge-chrome-extension.zip`
2. 打开 `chrome://extensions/`
3. 打开“开发者模式”
4. 点击“加载已解压的扩展程序”
5. 选择解压后的 `contentbridge-extension` 文件夹

## 如何确认插件已连接

安装完成后，刷新工作台页面，插件会向本地服务发送心跳。

也可以打开：

```text
http://127.0.0.1:3030/api/bridge/status
```

当返回类似结果时，说明插件在线：

```json
{
  "connected": true,
  "status": "connected",
  "statusLabel": "扩展在线"
}
```

## 使用流程

1. 在同一浏览器中登录微信公众号、知乎、B 站或小红书创作后台
2. 回到本地工作台 `http://127.0.0.1:3030`
3. 生成稿件
4. 点击一键发布所选平台
5. 插件领取任务后会打开官方页面并尽量填充标题、正文、标签和素材

## 当前插件版本

当前目录内 `manifest.json` 版本号为：

```text
1.0.19
```

## 注意事项

- 插件不会保存平台账号密码
- 插件默认不替用户点击最终“公开发布”按钮
- 最终发布前请在官方页面手动确认内容、封面、分类和可见范围
- 如果平台页面结构变化，可能需要手动补填少数字段

## 常见问题

### 1. 插件显示未连接

- 确认本地服务已启动
- 确认当前访问的是 `127.0.0.1:3030` 或 `localhost:3030`
- 确认扩展已经重新加载

### 2. 点击发布后只生成模拟结果

这是兜底行为，通常表示当前没有检测到插件在线或平台页面未就绪。

### 3. 官方页面打开了，但没有自动填入全部内容

可能原因包括：

- 平台页面结构发生变化
- 当前账号未登录或登录态失效
- 平台富文本编辑器位于复杂 iframe 中
- 平台限制脚本直接操作上传控件

此时可以配合交接包手动补充。
