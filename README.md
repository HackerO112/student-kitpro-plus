# 🎓 StudentKit Pro+

> **A free, open, browser-first toolkit for college students — ~40 tools in one place.**  
> 🌐 **Live app:** https://student-kit-proplus.zite.so/

<p align="center">
  <a href="https://student-kit-proplus.zite.so/" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_DEMO-student--kit--proplus.zite.so-0ea5e9?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Tools-%7E40-blueviolet?style=for-the-badge&logo=tools&logoColor=white" alt="Tools" />
  <img src="https://img.shields.io/badge/Price-FREE-brightgreen?style=for-the-badge&logo=money&logoColor=white" alt="Free" />
  <img src="https://img.shields.io/badge/Privacy-Browser--Only-ef4444?style=for-the-badge&logo=shield&logoColor=white" alt="Privacy" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/ZiteJS-AI-8B5CF6?style=for-the-badge&logo=node-js&logoColor=white" alt="ZiteJS" />
  <img src="https://img.shields.io/badge/YouTube_API-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube API" />
  <img src="https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini API" />
</p>

---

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

## 🤖 How it was built

This project was **completely created with the help of Zite AI (vibe coding)** — from scaffold to running app — and integrates the **YouTube API** and **Gemini API**. It was built by describing what the student toolkit should do and letting Zite AI generate the structure, components, and tool logic, then refining it into the live app at https://student-kit-proplus.zite.so/.

---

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
