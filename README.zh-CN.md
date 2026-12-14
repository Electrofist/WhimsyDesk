<h1 align="center">WhimsyDesk</h1>

<p align="center"><a href="README.md">English</a> · 简体中文</p>

<p align="center">
  <img src=".github/assets/hero.gif" alt="Mac 桌面上的 Desktop Fridge：冰箱门打开，冷雾涌出，文件被拖进冰箱" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Electrofist/whimsydesk/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Electrofist/whimsydesk/ci.yml?branch=main&style=flat-square&label=build" alt="构建状态"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-2B2118?style=flat-square&logo=apple&logoColor=white" alt="macOS 14 或更高版本">
  <img src="https://img.shields.io/badge/Swift-5.9%2B-B07A3E?style=flat-square&logo=swift&logoColor=white" alt="Swift 5.9 或更高版本">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-7C8410?style=flat-square" alt="MIT 许可证"></a>
</p>

<p align="center">
  <b>住在 Mac 桌面上、能收纳文件的拟物小物件。</b><br>
  一台冰箱、一个抽屉、一个邮筒和一台自动售货机。把文件拖进去，关上门，桌面就清爽了。<br>
  再次打开时，所有东西都在原来的位置。
</p>

<p align="center">
  <a href="https://whimsydesk.art"><b>whimsydesk.art</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Electrofist/whimsydesk/releases/latest"><b>下载</b></a> &nbsp;·&nbsp;
  <a href="#物件">物件</a> &nbsp;·&nbsp;
  <a href="#开始使用">开始使用</a> &nbsp;·&nbsp;
  <a href="docs/faq.md">常见问题（英文）</a>
</p>

<br>

## 物件

每个物件都是一个独立的小型 Mac 应用。免费、开源，欢迎改造。

| 物件 | 简介 | 下载 |
|---|---|---|
| <img src="objects/fridge/media/icon.png" alt="" width="48"><br>**Desktop Fridge**（桌面冰箱） | 一台复古冰箱，门很沉，会冒冷雾、结霜。 | [下载](https://github.com/Electrofist/whimsydesk/releases/download/downloads/Desktop-Fridge.dmg) |
| <img src="objects/drawer/media/icon.png" alt="" width="48"><br>**Desktop Drawer**（桌面抽屉） | 一个藏在屏幕底部的木抽屉。 | [下载](https://github.com/Electrofist/whimsydesk/releases/download/downloads/Desktop-Drawer.dmg) |
| <img src="objects/mailbox/media/icon.png" alt="" width="48"><br>**Desktop Mailbox**（桌面邮筒） | 一个红色邮筒，时不时会收到一封信。 | [下载](https://github.com/Electrofist/whimsydesk/releases/download/downloads/Desktop-Mailbox.dmg) |
| <img src="objects/vending/media/icon.png" alt="" width="48"><br>**Desktop Vending Machine**（桌面售货机） | 文件摆在小货架上，按下按钮，就掉下来一个。 | [下载](https://github.com/Electrofist/whimsydesk/releases/download/downloads/Desktop-Vending-Machine.dmg) |
| <img src="objects/vending-keypad/media/icon.png" alt="" width="48"><br>**Desktop Vending Machine Keypad**（键盘版售货机） | 同一台售货机，换成了键盘。输入编号，文件就掉下来。 | [下载](https://github.com/Electrofist/whimsydesk/releases/download/downloads/Desktop-Vending-Machine-Keypad.dmg) |

冰箱和抽屉还有 Windows 10 和 11 的测试版：[Desktop Fridge for Windows](https://whimsydesk.art/desktop-fridge-windows/)、[Desktop Drawer for Windows](https://whimsydesk.art/desktop-drawer-windows/)。

### Desktop Fridge

<p align="center">
  <img src="objects/fridge/media/open.png" alt="两扇门都打开的 Desktop Fridge，货架上的文件结了霜" height="400">
  &nbsp;
  <img src="objects/fridge/media/notes.gif" alt="在冰箱门上写便利贴，再用磁铁贴上一张照片" height="400">
</p>

把文件拖进去，关上门，就可以忘掉它们了。再打开时，它们还在原处，也许多了一点霜。

- **沉甸甸的门。** 抓住门的任何地方都能拉开。松手后门停在原处，只有快关上时才会自己合上。
- **里面很冷。** 开门时冷雾涌出。放了好几天的文件会慢慢结霜。
- **便利贴和磁铁。** 按住 ⌘ 点按冰箱门可以贴一张便利贴，把照片拖到门上就会用磁铁固定住。
- **放回原处（Put Back）。** 任何文件都能回到原来的位置，包括桌面上原来的那个地方。

<sub>文件存放在 <code>~/Fridge</code> &nbsp;·&nbsp; <a href="objects/fridge/README.md">使用说明（英文）</a></sub>

### Desktop Drawer

<p align="center">
  <img src="objects/drawer/media/closed.png" alt="Desktop Drawer：屏幕底部一个旧木抽屉，带黄铜拉手" width="560">
</p>

一个旧木抽屉，住在屏幕底部。拉出来，放进文件，再推回去。

- **分量感。** 有摩擦、软缓冲，撞到尽头时会轻轻弹一下。
- **声音。** 木头的轻敲声，还有跟着你的手移动的滑动声。
- **放回原处。** 文件会回到桌面上原来的准确位置。

<sub>文件存放在 <code>~/Desktop Drawer</code></sub>

### Desktop Mailbox

<p align="center">
  <img src="objects/mailbox/media/closed.png" alt="Desktop Mailbox：一个红色邮筒，投信口露出一封信" height="320">
  <img src="objects/mailbox/media/open.png" alt="打开门的邮筒：文件放在底部和架子上" height="320">
  <img src="objects/mailbox/media/letter-opening.png" alt="一封信从拆开的信封里滑出来" height="320">
</p>

一个立在杆子上的红色邮筒。时不时会有一封信从投信口送进来，等着你去读。

- **信件。** 精心挑选的短笺、电影、书和歌，还有很久以前的人写下的简短真实信件。从来没有广告，也不收任何推广费。可以设置来信频率，也可以暂停。
- **拆开信封。** 火漆印弹开，封口翻开，信纸滑出来。你可以回信，回信只保存在你的 Mac 上。
- **你的信。** 点按邮筒正面的信封，可以看到收到过的所有信。
- **藏东西的地方。** 最多可以放进 24 个文件，关上门即可。放回原处会把每个文件送回原来的位置。

<sub>文件存放在 <code>~/Mailbox</code> &nbsp;·&nbsp; <a href="objects/mailbox/README.md">使用说明（英文）</a></sub>

### Desktop Vending Machine

<p align="center">
  <img src="objects/vending/media/hero.gif" alt="文件被拖到售货机里，立在货架上，然后按下红色按钮，一个文件掉进取物口" width="400">
  <img src="objects/vending-keypad/media/hero.gif" alt="键盘版：输入编号，一个文件掉进取物口" width="400">
</p>

一台明黄色的小售货机，站在你的桌面上。你的文件就是零食，每个都摆在玻璃后面的货架上，挂着写有名字的标签。它有两个版本，选一个，或者两个都用。

- **按钮。** 按下文件下方的红色按钮，它就会被推下货架，掉进取物口。
- **键盘。** 输入像 B2 这样的编号，按 OK，那个文件就会掉下来。
- **取出来。** 把文件从取物口拖出来，或者右键点按并选择 Put Back，让它回到原来的位置。
- **十二个位置。** 把文件拖到窗口上，会显示它将站在哪里。放满时，屏幕会显示 SOLD OUT（售罄）。

<sub>按钮版：文件存放在 <code>~/Vending Machine</code> &nbsp;·&nbsp; 键盘版：文件存放在 <code>~/Vending Machine Keypad</code></sub>

## 开始使用

### 下载

点上方表格里的“下载”，下载就会开始。打开下载的文件，把应用拖进 **应用程序** 文件夹，然后从那里打开。免费，需要 macOS 14 或更高版本。

第一次打开时，macOS 可能会提示无法打开这个应用，因为它还没有在 Apple 注册。点按 **完成**，打开 **系统设置 → 隐私与安全性**，然后点按 **仍要打开**。只需要做一次。每个物件的详细说明都在[下载页面](https://github.com/Electrofist/whimsydesk/releases/latest)上（英文）。

### 从源代码构建

需要 macOS 14 或更高版本，以及 Apple 的命令行工具（`xcode-select --install`）。

```sh
git clone https://github.com/Electrofist/whimsydesk.git
cd whimsydesk/objects/fridge
./build.sh run
```

抽屉：`cd objects/drawer && bash build_app.sh`，然后打开 `build/Desktop Drawer.app`。邮筒：`cd objects/mailbox && ./build.sh run`。售货机：`cd objects/vending && ./build.sh run`（或 `objects/vending-keypad`）。

关于文件存放位置、权限，以及“无法打开”提示的问题，请看[常见问题](docs/faq.md)（英文）。

## 每个物件的承诺

- **文件只会被移动，绝不会被复制或删除，** 存放在一个可以在访达中打开的普通文件夹里。
- **放回原处（Put Back）** 会把文件送回它原来的位置。
- **静止时安安静静。** 没人碰它的时候，不跑计时器，也不轮询。
- **注重隐私。** 不联网，不追踪，不需要账号。

## 做一个你自己的物件

烤箱、工具箱、花盆，什么都可以。你只需要画两张图，模板会完成其余的工作，不需要会写 Swift。

```sh
scripts/new-object.sh "Air Fryer" your-github-username
cd objects/air-fryer && ./build.sh run
```

这样桌面上就会出现一个能用的物件。换上你的图，写好介绍，然后提交 pull request。详细步骤见[分步指南](docs/make-your-own.md)（英文）。也可以在免费编辑器 [Phoenix Code](https://phcode.dev) 里配合 [Desktop Objects Studio](https://github.com/Electrofist/desktop-objects-phoenix) 扩展，用可视化的方式完成。

## 社区

- 新物件的想法：欢迎提 [issue](https://github.com/Electrofist/whimsydesk/issues/new/choose) 或发起 [讨论](https://github.com/Electrofist/whimsydesk/discussions)。
- 参与贡献：[CONTRIBUTING.md](CONTRIBUTING.md)。请友善待人：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- 安全问题：[SECURITY.md](SECURITY.md)。

## 许可证

除非某个物件的 `object.json` 另有说明，本仓库的所有内容均采用 [MIT](LICENSE) 许可证。

<br>

<p align="center"><sub>由 <a href="https://github.com/Electrofist">Krrish Parmar</a> 从一台冰箱开始，由每一位添加物件的人共同建造。使用 <a href="https://phcode.dev">Phoenix Code</a> 制作。</sub></p>
