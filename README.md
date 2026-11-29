# ✦ TaskFlow Pro — All-in-One Task Manager, PDF Studio & Workspace

**TaskFlow Pro** is a 100% free, privacy-first, offline-ready **Progressive Web App (PWA)** combining a full-featured Task Manager, Kanban Board, Local File Vault, Web/YouTube Split Workspace, and **25+ client-side PDF & OCR tools**—with zero backend servers, zero subscriptions, and complete local storage via **IndexedDB**.

---

## ✨ Key Features

### 📋 Task Manager & Kanban Board
* **Full Task Details:** Title, notes, status (`To Do`, `In Progress`, `Completed`), priority (`Urgent`, `High`, `Medium`, `Low`), categories, due date & time, estimated duration, and reference links.
* **Subtasks & Attachments:** Built-in checklists and local file attachments saved directly in IndexedDB.
* **Kanban Board:** Drag-and-drop task cards smoothly between columns.
* **Search, Filter & Sort:** Instant search across titles, notes, and subtasks, plus multi-filter and sorting options.
* **Data Portability:** Export and import full JSON backups (including attachments and vault files) or CSV spreadsheets.

### 📄 Free PDF Studio (25+ Client-Side Tools)
All PDF processing runs locally in your browser—no file uploads to external servers:
* **Organize:** Merge PDF, Split PDF (custom ranges / fixed chunks / burst all), Organize / Remove / Extract Pages visually, Scan to PDF (mobile camera + B&W contrast filter).
* **Optimize & OCR:** Compress PDF (Lossless / Recommended / Extreme), Repair & Flatten PDF, **OCR (Extract Text from Images & Scanned PDFs)** powered locally by Tesseract.js.
* **Convert TO PDF:** JPG/PNG/WebP to PDF, Word (`.docx` / `.txt`) to PDF, Excel/CSV (`.xlsx` / `.csv`) to PDF, HTML / Markdown to PDF.
* **Convert FROM PDF:** PDF to JPG/PNG (single or ZIP), PDF to Word (`.doc`), PDF to Excel (`.xlsx`), PDF to PowerPoint (`.pptx`), PDF to Text, PDF to PDF/A.
* **Edit & Sign:** Interactive **Edit & Sign PDF** (draw signature or stamp text directly on pages), Rotate PDF, Add Watermark, Add Page Numbers, Crop PDF.
* **Security & Compare:** Protect PDF (AES-256 encryption), Unlock PDF, Interactive **Redact PDF** (permanent black-box flattening), Compare PDF (side-by-side text diff).

### 📤 Export, Share & Save Anywhere
Every converted file provides 4 instant actions:
1. **⬇️ Export / Download** directly to your device.
2. **📤 Share** via your phone or OS native Share Sheet (WhatsApp, Telegram, Email, Drive, AirDrop).
3. **💾 Save to File Vault** in your offline IndexedDB storage.
4. **📌 Attach to Task** with one click.

### 🌐 Web & YouTube Split Workspace
* Built-in browser panel with **Desktop Split-Screen mode** so you can watch tutorials or reference docs side-by-side with your tasks.
* Automatically converts YouTube video, Shorts, Live, and Playlist URLs into embedded players.
* Save and manage custom bookmarks locally.

### 📱 Cross-Device & Mobile App Ready (PWA)
* Responsive UI with Dark/Light mode and mobile bottom navigation bar.
* Installable on **Android, iOS, Windows, and macOS** when hosted over HTTPS (e.g., GitHub Pages).

---

## 🛠️ Tech Stack
* **Core:** Vanilla HTML5, CSS3, Modern JavaScript (ES6+)
* **Local Database:** Browser IndexedDB (`TaskFlowProDB`) + Offline Service Worker (`sw.js`)
* **Client-Side Libraries:** `@cantoo/pdf-lib`, `PDF.js`, `JSZip`, `Mammoth.js`, `SheetJS (xlsx)`, `html2canvas`, `PptxGenJS`, `Tesseract.js`

---

## 🚀 Quick Start

### 1. Run Locally
Clone or download this repository and open `index.html` in any modern browser:
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
