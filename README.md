# React Native Workshop: Day 2 setup

Do these steps while the class starts. When every box in the checklist is ticked, you are ready to build.

You need a **laptop** (Windows or Mac) and a **phone** (Android or iPhone). No phone? Pair with a friend. One working phone per pair is enough.

## Checklist

| # | What | How to check | Ready when you see |
|---|------|--------------|--------------------|
| 1 | Node.js 22 or newer | `node -v` | `v22.13.0` or a higher number |
| 2 | npm (comes with Node.js) | `npm -v` | Any number, for example `10.9.2` |
| 3 | VS Code | Open it from the Start menu | The VS Code window opens |
| 4 | Expo Go on your phone | Open the app | The Expo Go home screen |
| 5 | Free Expo account | Expo Go, then Profile | Your username |
| 6 | Test project runs on your phone | Steps in Part 3 below | "Welcome to Expo" on your phone |

Git is optional today. It is good to have: [git-scm.com/downloads](https://git-scm.com/downloads). Check with `git --version`.

---

## Part 1: Laptop

### Open the right terminal

- **Windows:** press the Windows key, type `cmd`, and open **Command Prompt**. Do not use PowerShell today. PowerShell often blocks `npx` with the error "running scripts is disabled on this system".
- **Mac:** press Cmd + Space, type `Terminal`, and press Enter.

### 1. Install Node.js

1. Go to [nodejs.org](https://nodejs.org).
2. Download the **LTS** version (22 or newer).
3. Run the installer. Keep every default option. Click Next until it finishes.
4. **Close the terminal and open a new one.** The old window does not know about Node.js yet.
5. Check it:

```
node -v
npm -v
```

You must see `v22.13.0` or higher for Node.js. A lower number (for example `v18` or `v20`) is too old: install the LTS version again.

### 2. Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com) and download it.
2. Run the installer. On Windows, tick **"Add to PATH"** when the installer asks.
3. Check it: open VS Code from the Start menu (Windows) or the Applications folder (Mac).

---

## Part 2: Phone

### 3. Install Expo Go

- **Android:** Play Store, search **Expo Go**, install.
- **iPhone:** App Store, search **Expo Go**, install.

Already have Expo Go? **Update it** from the store. An old Expo Go cannot open today's project.

### 4. Make a free Expo account

1. Open Expo Go.
2. Tap **Sign up** and make a free account (or go to [expo.dev/signup](https://expo.dev/signup)).
3. Stay logged in.

On iPhone the login is required. On Android it is not required today, but do it anyway.

---

## Part 3: Test that everything works

Run these commands one at a time in Command Prompt (Windows) or Terminal (Mac).

### 5. Go to a simple folder

```
cd Desktop
```

If your Desktop is inside OneDrive, or the folder path has spaces, use a plain folder instead:

```
cd C:\
mkdir apps
cd apps
```

### 6. Make a test project

```
npx create-expo-app@latest my-app
```

- It downloads a ready project. The first time takes a few minutes.
- If it asks "Ok to proceed? (y)", type `y` and press Enter.
- Wait until you see **"Your project is ready!"**

### 7. Go into the project and open it

```
cd my-app
code .
```

`code .` opens the folder in VS Code. If it does not work, open VS Code, click File, then Open Folder, and pick `my-app`.

### 8. Start the app

```
npx expo start --tunnel
```

- The first time, it may ask to install a tunnel helper (`@expo/ngrok`). Type `y` and press Enter.
- If Windows asks to allow Node.js through the firewall, click **Allow**.
- A big **QR code** appears. Keep this window open.

### 9. Open it on your phone

- **Android:** open Expo Go, tap **Scan QR code**, point at the QR code on your laptop.
- **iPhone:** open the **Camera** app, point at the QR code, tap the link. On the laptop, also run `npx expo login` with the same account.

The first load takes up to a minute. You are ready when you see **"Welcome to Expo"** on your phone.

To stop the app, click the terminal and press **Ctrl + C**.

---

## When something goes wrong

| You see | Do this |
|---------|---------|
| `'node' is not recognized` | Node.js is not installed, or the terminal was open before the install. Install it, then open a **new** terminal. |
| `running scripts is disabled on this system` | You are in PowerShell. Open **Command Prompt** instead. |
| `Project is incompatible with this version of Expo Go` | Update Expo Go from the Play Store or App Store. |
| The QR code loads forever on the phone | Use `npx expo start --tunnel`. Still stuck? Turn on your phone's hotspot, connect the laptop to it, and run `npx expo start`. |
| `npm install` is very slow | Campus Wi-Fi is busy. Wait, or use your phone's hotspot for this step. |
| `EPERM` or `operation not permitted` | Move the project out of OneDrive to a plain folder like `C:\apps`. |
| `no package.json found` | You are in the wrong folder. Run `cd my-app` first. |
| Red error screen on the phone | Read the first red line. It names the file and the line number. |

Still stuck? Raise your hand. Pair with a friend whose setup works, so you do not miss the class.

---

## Free AI helpers for today

You can use AI in the activity. These are free:

- **Gemini:** [gemini.google.com](https://gemini.google.com), sign in with Gmail.
- **ChatGPT:** [chatgpt.com](https://chatgpt.com).
- **GitHub Copilot Free:** inside VS Code, install the "GitHub Copilot" extension and sign in with a free GitHub account.
- **OpenCode:** [opencode.ai](https://opencode.ai), choose a model marked "Free".

How to use AI well: ask for **one small change** at a time, read which file it changed and why, run it on your phone, then ask for the next change.

## Learn more after the workshop

- React basics: [react.dev/learn](https://react.dev/learn)
- Expo docs: [docs.expo.dev](https://docs.expo.dev)
- TypeScript: [typescriptlang.org/docs](https://www.typescriptlang.org/docs/)
- Flexbox game: [flexboxfroggy.com](https://flexboxfroggy.com)
