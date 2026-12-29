<div align="center">

<img src="assets/hero.gif" width="800" alt="三条龙锻造 Hydra Forge 图标">

# Hydra Forge

**在 Mac 上把 `.ipa` 应用安装到 iPhone 和 iPad，并自动续期，让应用一直能打开。**

<a href="https://github.com/AndromedaOne1/HydraForge/releases/latest/download/HydraForge.dmg"><img src="assets/download-zh.svg" width="300" alt="下载 Mac 版"></a>

免费 · 20 MB · Apple 芯片 Mac（M1 或更新） · macOS 15 或更新

[Русский](README.md) · [English](README.en.md) · **中文**

</div>

![Forge 页面：把 IPA 文件拖到这里](assets/forge.png)

应用支持中文、英文和俄文，可在设置中切换语言。这里的截图为俄文界面。

## 功能

- **安装简单。** 拖入 `.ipa`，选择手机，点一下按钮。
- **自动续期。** 使用免费 Apple ID 时，应用有效期为 7 天，Hydra Forge 会提前续期。
- **支持 Wi-Fi。** 只有第一次需要数据线。
- **应用目录。** 添加链接，从中安装应用并一键更新。兼容 AltStore 和 SideStore 目录。
- **数据留在你的 Mac 上。** 账户和应用列表保存在本机，不会发给我们。

## 安装

1. 下载 [**HydraForge.dmg**](https://github.com/AndromedaOne1/HydraForge/releases/latest/download/HydraForge.dmg) 并打开。
2. 把 **Hydra Forge** 拖到右侧的 **«Программы»**（即“应用程序”文件夹），然后从那里打开。
3. macOS 会提示无法验证此应用。请点**“完成”**，不要点“移到废纸篓”。
4. 打开**“系统设置”→“隐私与安全性”**，向下滚动，点**“仍要打开”**。
5. **允许**访问本地网络，否则无法通过 Wi-Fi 找到手机。

出现提示是因为应用没有经过 Apple 公证，这是一项付费服务。

## 安装第一个应用

1. **用数据线连接手机**，解锁并点**“信任”**。手机会出现在左侧。
2. 打开账户页面，登录你的 Apple ID，免费账户即可。
3. 打开 **Forge**，拖入 `.ipa` 并开始安装。安装时请保持手机解锁。
4. 在手机上打开**“设置”→“隐私与安全性”→“开发者模式”**，只需一次。手机会重新启动。
5. 如果应用打不开：**“设置”→“通用”→“VPN 与设备管理”→** 你的 Apple ID **→“信任”**。

要自动续期，请让 Hydra Forge 保持运行（可以关闭窗口），并让手机连接同一个 Wi-Fi。

![应用目录页面](assets/catalog.png)

## 更新 Hydra Forge

从 1.1.0 版起，应用会自动更新：在启动时或睡眠唤醒后发现新版本，安装并重新启动。如果你当时正在使用，左下角会出现**“更新 Hydra Forge”**按钮。可以在设置中关闭自动更新。账户、手机和应用都会保留。更新后 macOS 可能会询问一次钥匙串密码：输入密码后点**“始终允许”**。

1.0.1 及更早版本需要手动更新一次：下载新的 DMG，退出应用（`⌘Q`），把新版本拖到“应用程序”并点**“替换”**。macOS 可能会再次要求**“仍要打开”**。

## 常见问题

<details>
<summary><b>里面自带应用吗？</b></summary>

没有，这只是安装工具。`.ipa` 文件或目录由你自己添加。请只安装你有权使用的应用。
</details>

<details>
<summary><b>可以安装多少个应用？</b></summary>

免费 Apple ID 每台设备最多三个，每周新增应用的数量也有限制。这是 Apple 的规定。
</details>

<details>
<summary><b>手机显示休眠或不在列表中</b></summary>

请解锁屏幕：休眠的 iPhone 会断开网络。如果还是找不到，请确认两台设备在同一个 Wi-Fi，或使用数据线。
</details>

<details>
<summary><b>我的 Apple ID 会发到哪里？</b></summary>

只发给 Apple，用于登录。密码和证书不会发给我们。登录时还会使用第三方 anisette 服务器 <code>ani.iloader.app</code>，可以在设置中更改。如果你添加目录，目录的所有者会看到你的 IP 地址，和访问任何网站一样。应用会在 GitHub 上检查新版本，不会发送你的任何信息。
</details>

<details>
<summary><b>还是不行</b></summary>

[告诉我们](https://github.com/AndromedaOne1/HydraForge/issues/new)你做了什么、看到了什么，以及左下角的版本号。页面是公开的，请不要附上日志、邮箱或设备编号。
</details>

## 测试环境

macOS 27.3 的 Mac，iOS 27 的 iPhone Air 和 iPhone 15 Pro Max。其他版本应该可以使用，但尚未测试。

---

<div align="center">

由 **Chimera Labs** 制作 · [所有版本](https://github.com/AndromedaOne1/HydraForge/releases) · [使用条款](LICENSE.md) · [开源库](THIRD-PARTY.md)

Hydra Forge 与 Apple 无关。iPhone、iPad 和 Mac 是 Apple Inc. 的商标。

</div>
