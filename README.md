<p align="center">
  <img src="laya.png" width="110" alt="Laya logo">
</p>

<h1 align="center">Laya Care downloads</h1>

<p align="center">Small, calm Mac apps that look after you while you work.<br>No account. No trackers. Your data stays on your Mac.</p>

| | App | What it is | Download |
|---|---|---|---|
| <img src="laya.png" width="44" alt=""> | **Laya 1.1** | A caretaker widget: one calm rhythm for your eyes, your body and your drinks. | [Laya-1.1.dmg](https://github.com/Laya-Care/downloads/raw/main/Laya-1.1.dmg) (4.9 MB) |
| <img src="minitab.png" width="44" alt=""> | **MiniTab 1.1** | A Command+Tab replacement that shows only the windows of the desktop you are on. | [MiniTab-1.1.dmg](https://github.com/Laya-Care/downloads/raw/main/MiniTab-1.1.dmg) (2.1 MB) |

**You need:** a Mac with Apple Silicon (M1 or newer) and macOS 14 or newer.

## How to install

1. Download the `.dmg` file and open it.
2. Drag the app to the **Applications** folder.
3. Open the app from Applications.

## The first time you open it

These apps are not checked by Apple, so macOS stops them once. This is normal.

1. macOS says it could not verify the app. Press **Done**.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to **Security**. You will see the app's name there. Press **Open Anyway**.
4. Confirm with your Mac password or Touch ID.

You do this only once for each app.

If the app still does not open, run this line in Terminal (change the name for MiniTab):

```bash
xattr -dr com.apple.quarantine /Applications/Laya.app
```

## Permissions

Each app asks only when a feature first needs it. You can change any of them later in System Settings → Privacy & Security.

**Laya**

- Automation: to show and control Spotify or Apple Music.
- Microphone: only for a live talk with Laya.
- Location: only for the weather, and only a rough position.
- Calendars and Reminders: only if you switch them on.
- Accessibility: only for "stay green" and the kids' limits.

**MiniTab**

- Accessibility: needed. It is used to see key presses, read window titles and bring a window to the front. Until you allow it, MiniTab does nothing and the system Command+Tab keeps working.
- Automation: only if you switch on "Show browser tabs".

After an update, macOS may ask for these permissions again.

## AI in Laya

Laya works without any key, with the AI on your Mac. If you want, you can add your own Claude or ChatGPT key in Settings → AI. Keys are kept in the macOS Keychain.

## Check your download

```bash
shasum -a 256 ~/Downloads/Laya-1.1.dmg
```

| File | SHA-256 |
|---|---|
| Laya-1.1.dmg | `e5c5dcff69be971d8b9dff3ef760f9c598cae51454e757dc7863c233c5ed9249` |
| MiniTab-1.1.dmg | `54a2407b823e1f9521713178c8126998c8f8c8149cd58b9562f08146670b41f6` |

---

Laya is a helper for healthy work habits. It is not medical advice.
