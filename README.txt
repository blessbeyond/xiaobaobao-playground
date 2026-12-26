小包包的奇妙乐园 - 第一版 PWA

文件说明：
- index.html：游戏入口
- style.css：界面样式
- app.js：五个小游戏的交互逻辑
- manifest.webmanifest：PWA 安装信息
- sw.js：离线缓存

如何安装到 Android：
1. 将整个文件夹上传到支持 HTTPS 的静态网站托管服务（例如 GitHub Pages、Netlify 或 Cloudflare Pages）。
2. 用小米手机 Chrome 打开部署后的网址。
3. 点击浏览器菜单，选择“安装应用”或“添加到主屏幕”。
4. 安装后可从桌面启动；首次打开需联网加载，之后可离线使用。

注意：直接从手机文件管理器打开 index.html 不具备完整 PWA 安装能力；必须通过 HTTPS 网站访问。
