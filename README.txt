俄罗斯方块 iPhone 网页 App

文件：
- index.html：游戏本体
- manifest.webmanifest：添加到主屏幕配置
- sw.js：离线缓存
- icon-192.png / icon-512.png：应用图标

部署建议：
1. 在 GitHub 新建一个独立 Public repository，例如 tetris-iphone。
2. 将本压缩包内全部文件上传到仓库根目录。
3. Settings -> Pages -> Deploy from a branch -> main -> /(root) -> Save。
4. 等待部署完成后，用 iPhone 的 Safari 打开 GitHub Pages 提供的网址。
5. 点 Safari 分享按钮 -> 添加到主屏幕 -> 添加。
6. 从主屏幕图标启动即可。首次打开需联网完成缓存，之后支持离线游玩。

注意：不要把这些文件覆盖到现有的 adf-freight-calculator 仓库。
