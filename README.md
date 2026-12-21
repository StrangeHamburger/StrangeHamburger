<img src="./assets/desktop.svg" width="100%" alt="一张桌面截图：右上角悬浮着灵动岛，中间一扇笔记窗口写着「世界头条切片」的进度，右下角是桌面宠物团团，底部是任务栏">

我做的东西基本分三种：在桌面上捣乱的小部件、手搓的三维场景、把一堆混乱数据收成一张能看懂的图。

共同点是不用 UI 库，能自己画就自己画；以及不达标的数字会写在 README 里，不藏。

### 做的东西

**桌面部件**

- **[灵动岛](https://github.com/StrangeHamburger/Q-Dynamic-Island)** — 贴在 Windows 屏幕顶端的黑药丸，显示并控制正在播放的音乐。悬停放大、贴顶收拢成细条、点击穿透、波浪可视化；媒体信息直接读系统 GSMTC 会话
- **[团团](https://github.com/StrangeHamburger/Round-table-pet)** — 一颗会呼吸、会眨眼、跟着音乐节拍摆动的透明大圆球，能抚摸、能甩飞，不占任务栏

**三维场景**

- **[QQ Hamburger Blog](https://github.com/StrangeHamburger/QQ-Hamburger-blog)** — 开场是一间手搓的 Three.js 房间：吊灯、挂画、汉堡、可乐、立体键盘笔记本。点笔记本镜头推近，真实网站的 DOM 直接投影进三维场景

**数据管线**

- **[世界头条切片](https://github.com/StrangeHamburger/Word-Headlines-Snapshot)** — 每 12 小时抓一次 17 个国家的 Google News Top Stories，算出共识 / 本期未包含 / 议程偏移 / 时间变化四类标记，渲染成一个能漫游的三维地球观测站。每天自动出两张快照

### 现在

在拧世界头条切片的跨语言聚类：同文字召回 0.51，离 0.70 的目标还差一截，跨文字 0.72 先过了线，阈值继续校准。接下去是部署，以及把「本期未包含」那条诚实性守卫再收紧一层。

- 网站 · **[qqhamburger.top](https://qqhamburger.top)**
- 邮箱 · **1816414891@qq.com**