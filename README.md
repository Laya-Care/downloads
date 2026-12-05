<p align="center">
  <img src="laya.png" width="110" alt="Laya logo">
</p>

<h1 align="center">Laya Care downloads</h1>

<p align="center">Small, calm Mac apps that look after you while you work.<br>No account. No trackers. Your data stays on your Mac.</p>

| | App | What it is | Download |
|---|---|---|---|
| <img src="laya.png" width="44" alt=""> | **Laya 1.2** | A caretaker widget: one calm rhythm for your eyes, your body and your drinks. | [Laya-1.2.dmg](https://github.com/Laya-Care/downloads/raw/main/Laya-1.2.dmg) (5.1 MB) |
| <img src="minitab.png" width="44" alt=""> | **MiniTab 1.2** | A Command+Tab replacement that shows only the windows of the desktop you are on. | [MiniTab-1.2.dmg](https://github.com/Laya-Care/downloads/raw/main/MiniTab-1.2.dmg) (2.0 MB) |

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
- An administrator's password, once: only if you switch on "Use Laya on every account of this Mac" for the kids' limits. macOS asks in its own window; Laya never sees the password.

**MiniTab**

- Accessibility: needed. It is used to see key presses, read window titles and bring a window to the front. Until you allow it, MiniTab does nothing and the system Command+Tab keeps working.
- Automation: only if you switch on "Show browser tabs".

After an update, macOS may ask for these permissions again.

## AI in Laya

Laya works without any key, with the AI on your Mac. If you want, you can add your own Claude or ChatGPT key in Settings → AI. Keys are kept in the macOS Keychain.

## Check your download

```bash
shasum -a 256 ~/Downloads/Laya-1.2.dmg
```

| File | SHA-256 |
|---|---|
| Laya-1.2.dmg | `eddb32f42172baddc0561aee80990b86a60b175d905d89fab9fd2d30aa4f0ffb` |
| MiniTab-1.2.dmg | `8d6449f4b22c988dbba60d0b1f123d613e0cb315d56ff46021065906b5237b0a` |

---

Laya is a helper for healthy work habits. It is not medical advice.
