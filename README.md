<div align="center">

# 🏘️ The Commons

**Private chats, groups, and files — all in one place.**

A complete real-time chat app that lives in a **single HTML file**. No build step, no server to run, no framework. Open it, sign in, and start talking.

![Single file](https://img.shields.io/badge/single--file-HTML-d7a454)
![Firebase](https://img.shields.io/badge/backend-Firebase-86b897)
![Offline](https://img.shields.io/badge/offline-IndexedDB-e08a6c)
![Mobile friendly](https://img.shields.io/badge/mobile-friendly-24392f)

**Made by [Alamin Opemipo Abisiga](https://github.com/lord-999999) (AKA lord-maker, [@lord-999999](https://github.com/lord-999999) on GitHub) and PALMEGA AI.**

</div>

---

## 📖 What is The Commons?

The Commons is a modern messaging app built around three ideas:

1. **Simple to deploy.** The whole app is one file, `The-Commons-Officially.html`. Add your Firebase config and host it anywhere that serves static files (GitHub Pages, Netlify, Firebase Hosting, or even opened locally).
2. **Friendly to the free plan.** It is designed for Firebase's free **Spark plan**. Files are sent in small chunks and deleted from the cloud once everyone has saved them, so your storage stays tiny.
3. **Your history stays with you.** Messages and files are saved on each person's device (IndexedDB), so chats open instantly and can be read offline. Chats can also be backed up to a file and restored later.

It has a warm, dark "forest and gold" look, a layout that adapts from phone to desktop, and a slide-out sidebar on mobile.

---

## ✨ Features

### 💬 Conversations
- **Private 1-to-1 chats** with anyone who has an account (search by name or email).
- **Group chats** with a name, multiple members, and a setting for whether any member may add others.
- **Group management:** view members, add people later, and remove members.
- **✨ AI chat** powered by **Gemini 2.5 Flash** through Firebase AI, always online and ready to answer.
- **Live presence:** see who is online, with status dots in the chat list.
- **Unread badges** on each chat, plus optional **browser notifications** for new messages.

### ✉️ Messaging
- **Real-time delivery** using Cloud Firestore.
- **Delivery and read ticks** (✓ sent, ✓✓ delivered or read) on your own messages.
- **Replies:** tap Reply or **swipe a message** to quote it.
- **Edit** your own text messages (within a 15-minute window) and **delete** them for everyone.
- **Remove from this device** to clear a message from your copy only, without affecting anyone else.
- **Copy** and **🔊 Speak** (text-to-speech) on messages from others.
- **🎤 Voice-to-text** in the composer on browsers that support speech recognition.

### 📎 Photos, videos and files
- Send images, videos, and any other file up to **10 MB**.
- Large photos are **compressed automatically** before sending to save your quota.
- Files travel through Firestore in ~700 KB chunks, are saved to every recipient's device, and are then **removed from Firestore** to free space.
- Images and videos preview inline; other files appear as download cards.
- Failed downloads can be retried with a tap, and pending downloads resume automatically when you come back online.

### 📴 Offline-first storage
- Every message, file, chat list, and people list is cached in **IndexedDB**, with a separate database for each account, so accounts never mix on a shared device.
- Chats open instantly from your device, even with no connection.
- Background listeners keep other chats up to date while you read one.
- The app asks the browser for persistent storage so your history is not cleared unexpectedly.

### 💾 Backup, export, import and restore
- **Export** one chat or **all chats** to a single `.json` file, optionally including photos, videos, and files.
- Optionally pull **older messages from the server** when exporting a single chat.
- **Import** one or more backup files, or **drag and drop** a file onto the window.
- A preview lets you choose which chats to import.
- Chats you are still part of are **merged** into the live conversation, and your live copy always wins.
- Chats you have left, or that came from another account, become **read-only 📁 archives** you can remove at any time.
- Imports are saved **on the device only**, with nothing uploaded and no Firestore writes.
- Older single-chat exports still import.
- Imported content is sanitised, so unsafe links and file types are neutralised.

### 🔐 Accounts and security
- Email and password sign-in and sign-up with friendly error messages.
- **👁️ Show / hide password eye button** on sign-in, sign-up, and the delete-account confirmation, so you can check what you typed.
- Change your display name at any time.
- **Delete account** (with password confirmation) removes your profile and signs you out everywhere.
- Passwords are hidden again automatically after you sign out.

---

## 🧱 Tech stack

| Layer | What it uses |
| --- | --- |
| UI | Plain HTML, CSS, and JavaScript (ES modules), all in one file |
| Auth | Firebase Authentication (email and password) |
| Database | Cloud Firestore |
| AI | Firebase AI Logic with Gemini 2.5 Flash |
| Local storage | IndexedDB (messages, files, chat directory, imported archives) |
| Fonts | Fraunces and Inter from Google Fonts |

---

## 🚀 Getting started

### 1. Create a Firebase project
1. Go to the [Firebase console](https://console.firebase.google.com/) and create a project (the free **Spark** plan is enough).
2. Add a **Web app** and copy its config.
3. Enable **Authentication → Email/Password**.
4. Create a **Cloud Firestore** database.
5. For the AI chat, enable **Firebase AI Logic** with the Gemini Developer API.

### 2. Add your config
Open `The-Commons-Officially.html`, find the `firebaseConfig` object near the top of the script, and replace it with your own values.

### 3. Set your Firestore rules
Your rules must allow signed-in users to work with the collections the app uses:

- `users`
- `conversations`
- `conversations/{id}/messages`
- `conversations/{id}/chunks` (temporary file chunks)

If sending a file shows a permissions error, the `chunks` rule is missing.

> Tip: you can enable a Firestore **TTL policy** on the chunk documents so any file nobody collects expires on its own.

### 4. Host it
Upload the file to any static host, such as **GitHub Pages**, Netlify, Vercel, or Firebase Hosting, and add your site's domain under **Authentication → Settings → Authorized domains**.

---

## 🗂️ Backup file format

Backups are plain JSON with this shape:

```json
{
  "app": "the-commons",
  "version": 2,
  "exportedAt": "2026-12-12T10:00:00.000Z",
  "exportedBy": { "uid": "…", "name": "…" },
  "includesMedia": true,
  "chats": [
    {
      "id": "…",
      "title": "Weekend plans",
      "type": "group",
      "members": ["…"],
      "memberNames": { "…": "…" },
      "messages": [{ "id": "…", "data": { "text": "Hello!" } }]
    }
  ],
  "media": [{ "key": "chatId/messageId", "name": "photo.jpg", "mime": "image/jpeg", "b64": "…" }]
}
```

> ⚠️ Backups are **not encrypted**. Anyone who has the file can read the chats inside it, so store it somewhere private.

---

## 🔒 Privacy notes

- Messages are stored in your Firebase project, so **you control the data**.
- Shared files are deleted from Firestore after delivery; the saved copies live on users' devices.
- "Remove from this device" only affects the copy on that device.
- Deleting an account removes the profile and signs the user out.

---

## 🗺️ Project layout

```
.
├── The-Commons-Officially.html   # the entire app
└── README.md                     # this file
```

---

## 👤 Credits

**The Commons** was created by:

- **Alamin Opemipo Abisiga**, also known as **lord-maker** (**[@lord-999999](https://github.com/lord-999999)** on GitHub; site: `lord-999999.github.io`)
  🔗 GitHub profile: **https://github.com/lord-999999**
- **PALMEGA AI**

If you use, fork, or build on this project, please keep this credit.

---

## 🤝 Contributing

Ideas, bug reports, and pull requests are welcome. Open an issue to describe what you would like to change, or fork the repo and send a PR.

<div align="center">

**Made with care by Alamin Opemipo Abisiga (@lord-999999) and PALMEGA AI** 🏘️

</div>
