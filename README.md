<img src=".github/readme-cover.svg" width="100%" alt="StudentKit Pro+ — One place for coursework." />

[Visual tour](#tour)　·　[**Launch the toolkit ↗**](https://student-kit-proplus.zite.so/)　·　[Tool index](#guide-1)　·　[Run it locally](#guide-2)　·　[How it was built](#guide-3)

# StudentKit Pro+

Choose a tool by task. Work with text or code, prepare a practical file, then use the image and PDF utilities to get it ready for submission.

> **Moving to Android?**  
> The [Android edition](https://github.com/HackerO112/studentkit-pro-android) bundles the toolkit locally for offline use.

<sub>I used Zite AI to build this app. The development notes below describe the process.</sub>

---

<a name="tour"></a>

## Find a tool for a deadline

<a href=".github/walkthrough.jpg"><img src=".github/walkthrough.jpg" width="100%" alt="StudentKit home page with a search field, categories and pinned tools." /></a>

<sub>Local captures of the web home component with test routing.</sub>

1. Enter `PDF` in search to narrow the list.
2. Select a matching tool, such as Merge PDF.
3. In the full app, add the source documents, review their order and export the result.

### Search results

<a href=".github/after.jpg"><img src=".github/after.jpg" width="100%" alt="The same screen filtered to PDF tools." /></a>

The same screen filtered to PDF tools.

## 🚀 What is it?

**StudentKit Pro+** is a complete, free, public toolkit built for college students. It bundles about **40 small tools** that cover everything a student touches day to day — **PDFs, documents, practical/lab files, studying, images, code, and plain text** — all inside a single app.

### The core idea
You're a student. You have lab reports to format, PDFs to merge, watermarks to strip, CGPA to track, deadlines to meet, and code to tidy. Instead of opening ten different websites, StudentKit Pro+ puts all of it in one place, works offline-first, and keeps your files private.

### Privacy by design
- ✅ **Files are processed entirely in your browser** — nothing is uploaded to a server.
- ✅ **No account required** to use any tool.
- ✅ Optional sign-in (emailed code) only to **sync** your stamps, signatures, and study data across devices.

---

## ✨ Highlights

<details>
<summary><b>🔍 Smart home &amp; command palette</b></summary>
A searchable home screen with pinned and recent tools, plus a ⌘K command palette to jump straight to any tool.
</details>

<details>
<summary><b>🛠️ Stamp Studio</b></summary>
Design editable seals/stamps and place them on PDFs or images. Great for assignment covers and practical files.
</details>

<details>
<summary><b>🧼 Watermark remover</b></summary>
Remove watermarks from your own documents and images — processed locally, never uploaded.
</details>

<details>
<summary><b>📓 My Semester dashboard</b></summary>
Track attendance, CGPA, assignment deadlines, your timetable, and a focus/Pomodoro streak — all in one dashboard.
</details>

<details>
<summary><b>📱 PWA ready</b></summary>
Installable as a Progressive Web App so it feels like a native student toolkit on your phone or laptop.
</details>

---

<a name="guide-1"></a>

## 🧰 ~40 Tools, grouped by category

| PDF & Documents | Study & Semester | Images | Code & Text | Practical / Lab |
|---|---|---|---|---|
| Merge PDF | CGPA Calculator | Image Compressor | JSON Formatter | Practical File |
| Split PDF | Attendance Tracker | Image Converter | Regex Tester | Code to PDF |
| Images → PDF | Assignment Tracker | Image Watermark Remover | Password Generator | Cover Page |
| Organize PDF | Pomodoro Timer | QR Code Generator | Text Compare | Citation |
| PDF → Images | Timetable Maker | Passport Photo | Word Counter | Index Page |
| Page Numbers | Flashcards | Background Remover | Case Converter | |
| Watermark PDF | Notes | Stamp Studio | | |
| Watermark Remover PDF | | Signature Maker | | |
| Compress PDF | | | | |
| Unlock / Protect PDF | | | | |
| Stamp / Sign PDF | | | | |
| Word ⇄ PDF | | | | |
| PDF → Text | | | | |

---

## 🏗️ Tech stack

- **React 18** + **TypeScript** — UI and type safety
- **Vite** — fast dev server and production build
- **Tailwind CSS** + **Radix UI** + **Framer Motion** — styling, accessible components, animations
- **Lucide React**, **Sonner**, **React Hook Form**, **Zod**, **TanStack Query**, **Recharts**, **Tiptap**
- **pdf-lib**, **pdf.js-dist**, **docx**, **mammoth**, **jszip** — document handling in the browser
- **ZiteJS** — app runtime, backend, auth, and sync
- **YouTube API** — video/learning integrations
- **Gemini API** (@google/generative-ai) — AI features

---

<a name="guide-3"></a>

## 🤖 How it was built

This project was **completely created with the help of Zite AI (vibe coding)** — from scaffold to running app — and integrates the **YouTube API** and **Gemini API**. It was built by describing what the student toolkit should do and letting Zite AI generate the structure, components, and tool logic, then refining it into the live app at https://student-kit-proplus.zite.so/.

---

<a name="guide-2"></a>

## 🛠️ Run it locally

```bash
# install dependencies
yarn install

# start the dev server
yarn dev

# build for production
yarn build

# preview the production build
yarn preview
```

Requires **Node.js** and **Yarn**.

---

## 🆓 Free alternative to paid tools

StudentKit Pro+ is free and browser-first. It replaces a stack of paid student subscriptions with ~40 private tools in one app:

| Paid tool | What people pay for | Free alternative in StudentKit Pro+ |
| :--- | :--- | :--- |
| **Adobe Acrobat Pro** | Subscription for PDF editing, merging, compressing and signing | Free browser PDF merge, split, compress, organize, sign, stamp and convert tools |
| **Smallpdf Pro** | Paid limits for PDF and image conversions | Free PDF and image tools that process files locally in the browser |
| **CamScanner Pro** | Subscription for scanning and PDF creation | Free Images to PDF, passport photo, watermark and document tools |
| **Quizlet Plus** | Subscription for flashcards and study modes | Free flashcards, notes, CGPA calculator, attendance and semester dashboard |
| **Notion Plus** | Paid workspace for notes and planning | Free semester dashboard, notes, deadlines, timetable and Pomodoro timer |
| **Forest** | Paid focus timer app | Free Pomodoro timer with focus streak tracking |
| **remove.bg paid plans** | Paid credits for background removal | Free local background remover, image compressor and converter |

## 📄 License

This project is **free and public** for students. Use it, share it, and build on it.

---

<p align="center">
  <b>Made with ❤️ for college students</b> · <a href="https://student-kit-proplus.zite.so/">student-kit-proplus.zite.so</a>
</p>
