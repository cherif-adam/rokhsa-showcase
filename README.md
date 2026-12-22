# Rokhsa

**English** · [Français](README.fr.md)

**A citizen follows their building permit file online, in French, Arabic or English.**
They log in with what is printed on the receipt, then see where the file is, what to do and what comes next.

> Portfolio project by **Adam Cherif**, junior developer in Tunisia ([LinkedIn](https://www.linkedin.com/in/adam-cherif-dev)). Laravel 13, MySQL, Tailwind CSS.
> The commune is **fictional**, there are **no real users**, and it is **not online yet**. Not an official service.
>
> **The source code is private. I can show it in an interview or give access on request.**

![Demo: home page, login, a file with missing documents, the same file in Arabic, then the house that grows stage by stage up to its blue front door](media/demo.gif)

## Screenshots

| Home | Login, with the receipt beside the form |
|---|---|
| ![Home page](media/1-home.png) | ![Login page](media/2-login.png) |

| File with missing documents: one wall is missing too | Technical review: the ground floor is up |
|---|---|
| ![File page asking for two documents](media/3-file.png) | ![File page in technical review, with the model of the ground floor](media/7-model.png) |

| Permit delivered: the blue front door | How the house works |
|---|---|
| ![Delivered permit](media/6-delivered.png) | **The house grows with the file.** An architect's model gains one part at each stage, then the front door appears. It is **a 3D image made with Blender**, not a photo. A line drawing from the same 3D model loads with the text; the image appears over it, 60 KB at most. On a slow network the lines simply stay, and the page still says everything in text. |

| Arabic on a phone | Arabic PDF |
|---|---|
| <img src="media/4-arabic-phone.png" alt="File page in Arabic on a phone, right to left" width="300"> | <img src="media/5-pdf-arabic.png" alt="PDF summary of a file in Arabic" width="450"> |

## Three problems I solved

**1. One visitor could block everybody.**
Login attempts are limited to stop guessing. Behind the proxy of a hosting provider, all visitors can look like one address, so one person's wrong passwords would lock out all the others. The app now reads the real visitor address, only from a proxy it has been told to trust, so a visitor cannot fake it.

**2. Arabic in a PDF.**
Arabic letters must join and read from right to left, and many PDF tools get this wrong. I tested a tool on real Arabic text before choosing it (mPDF with an embedded Arabic font), then built the PDF on it.

**3. The page jumped while loading.**
On phones, content moved under the reader's eyes: a button appeared late, and then fonts arrived late. My checks on my PC missed the font problem; the automatic checks on Linux caught it. I fixed both causes and added a test for it.

## How it is built

```mermaid
flowchart LR
    C["Citizen<br>phone or computer"] --> W["Web pages<br>Blade + Tailwind"]
    W --> P["Access rules<br>login, limits, policies"]
    P --> D["Business rules<br>one class per action<br>+ workflow table"]
    D --> DB[("MySQL<br>files + history")]
    W --> PDF["PDF<br>mPDF"]
```

- Each change to a file goes through one business class, and writes a history line in the same database transaction.
- One table says which step can follow which, and which staff role may do it.
- Permissions are checked again inside the business classes, not only on the pages.

## Technologies

PHP 8.4 · Laravel 13 · Blade · Tailwind CSS 4 · a little plain JavaScript · MySQL 8.4 · mPDF · Pest · Larastan · Pint · Docker Compose · GitHub Actions

## Quality

- **866 tests** (2586 assertions) passed on MySQL, 22 December 2026.
- Static analysis (Larastan level 6) and code style (Pint) pass.
- The house has its own browser test, in Chromium and WebKit: broken picture, slow network, data saver, no JavaScript, reduced motion.
- GitHub Actions runs these checks on every push to the private repository.

## What works today, and what does not

**Works:** citizen login, file page (stage, documents, decision, history), a house that grows with the file, print view and PDF, French, Arabic and English, fictional demo data.

**Planned, not built:** staff back office, import of files from existing software, AI assistant, online demo.

The staff rules already exist in the code and are tested, but **there are no staff screens yet**. The Arabic wording has not been checked by a professional translator.

## About

The subject comes from my 2025 internship. This version is a new build with a fictional commune, made with AI help (Claude Code).

Contact: [Adam Cherif on LinkedIn](https://www.linkedin.com/in/adam-cherif-dev).

© 2026 Adam Cherif. All rights reserved. No licence is given to copy or reuse the content of this repository.
