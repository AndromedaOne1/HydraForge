<div align="center">

<img src="assets/hero.gif" width="800" alt="Three dragons forging the Hydra Forge icon">

# Hydra Forge

**Installs `.ipa` apps on your iPhone and iPad from a Mac, then renews them so they keep opening.**

<a href="https://github.com/AndromedaOne1/HydraForge/releases/latest/download/HydraForge.dmg"><img src="assets/download-en.svg" width="300" alt="Download for Mac"></a>

Free · 20 MB · Apple silicon Mac (M1 or later) · macOS 15 or later

[Русский](README.md) · **English** · [中文](README.zh.md)

</div>

![The Forge screen, where you drop an IPA file](assets/forge.png)

The app speaks English, Russian and Chinese: **Settings → Language**. The screenshots here are in Russian.

## What it does

- **Easy installs.** Drop an `.ipa`, pick your phone, press one button.
- **Automatic renewal.** With a free Apple ID an app works for 7 days. Hydra Forge renews it ahead of time.
- **Works over Wi-Fi.** You need the cable only once.
- **Catalogs.** Add a link, install apps from it and update them with one click. AltStore and SideStore catalogs work.
- **Stays on your Mac.** Your account and app list are stored with you, not with us.

## Install

1. Download [**HydraForge.dmg**](https://github.com/AndromedaOne1/HydraForge/releases/latest/download/HydraForge.dmg) and open it.
2. Drag **Hydra Forge** onto the folder on the right (**«Программы»**, your Applications folder) and open it from there.
3. macOS says it cannot verify the app. Press **Done**, not Move to Trash.
4. Open **System Settings → Privacy & Security**, scroll down and press **Open Anyway**.
5. **Allow** access to the local network, or your phone will not be found over Wi-Fi.

The warning appears because the app is not notarized by Apple, which is a paid service.

## Your first app

1. **Connect the phone with a cable**, unlock it and tap **Trust**. It appears on the left.
2. Open **Accounts** and sign in with your Apple ID. A free one is fine.
3. Open **Forge**, drop the `.ipa` there and start the installation. Keep the phone unlocked.
4. On the phone, turn on **Settings → Privacy & Security → Developer Mode** once. The phone restarts.
5. If the app does not open: **Settings → General → VPN & Device Management →** your Apple ID **→ Trust**.

For renewals, keep Hydra Forge running (you can close the window) and the phone on the same Wi-Fi.

![The Catalog screen](assets/catalog.png)

## Updating Hydra Forge

From version 1.1.0 it updates itself: it finds a new version at launch or after sleep, installs it and restarts. If you are busy at that moment, an **Update Hydra Forge** button appears at the bottom left. You can turn this off in Settings. Your account, phones and apps stay. After an update macOS may ask for your keychain password once: enter it and press **Always Allow**.

Versions 1.0.1 and older need one manual update: download the new DMG, quit the app (`⌘Q`), drag the new one into Applications and press **Replace**. macOS may ask for **Open Anyway** again.

## Questions

<details>
<summary><b>Are there any apps inside?</b></summary>

No, this is only an installer. You add the `.ipa` file or the catalog yourself. Install only what you have the right to use.
</details>

<details>
<summary><b>How many apps can I install?</b></summary>

With a free Apple ID, up to three per device, with a limit on new apps per week. These are Apple's rules.
</details>

<details>
<summary><b>My phone is asleep or missing from the list</b></summary>

Unlock the screen: a sleeping iPhone leaves the network. Still missing? Check that both are on the same Wi-Fi, or use the cable.
</details>

<details>
<summary><b>Where does my Apple ID go?</b></summary>

To Apple, to sign in. Your password and certificate are not sent to us. Signing in also uses a third-party anisette server, <code>ani.iloader.app</code>, which you can change in Settings. If you add a catalog, its owner sees your IP address, like any website. The app looks for new versions on GitHub and sends nothing about you.
</details>

<details>
<summary><b>Nothing helped</b></summary>

[Tell us](https://github.com/AndromedaOne1/HydraForge/issues/new) what you did, what you saw and the build number from the bottom left. The page is public, so leave out logs, emails and device numbers.
</details>

## Tested on

A Mac with macOS 27.3, iPhone Air and iPhone 15 Pro Max with iOS 27. Other versions should work but have not been tested yet.

---

<div align="center">

Made by **Chimera Labs** · [All versions](https://github.com/AndromedaOne1/HydraForge/releases) · [Terms](LICENSE.md) · [Open source libraries](THIRD-PARTY.md)

Hydra Forge is not affiliated with Apple. iPhone, iPad and Mac are trademarks of Apple Inc.

</div>
