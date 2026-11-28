<div align="center">

# Pranit Srivastava

### Full-stack & mobile engineer · AI-powered products, from first commit to the App Store

[![Expo](https://img.shields.io/badge/Expo_55-React_Native-000020?logo=expo&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#)
[![Flask](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)](#)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)](#)
[![GCP](https://img.shields.io/badge/Google_Cloud-Cloud_Run-4285F4?logo=googlecloud&logoColor=white)](#)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-R2-F38020?logo=cloudflare&logoColor=white)](#)
[![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)](#)

**[hiveapptech.com](https://hiveapptech.com)** · **[albumhive.com](https://albumhive.com)**
**[slamhive.com](https://slamhive.com)** · **[lookshive.com](https://lookshive.com)**

</div>

---

## About

I build and ship complete products: mobile apps, web apps, APIs, cloud infrastructure, billing, and store releases. Under **HiveApp Technologies LLC** I have built a family of AI-powered apps, one of them live on the App Store and Google Play. This page shows what I built and how. Application Source is Private, however, get in touch and I can provide details (see below).

> The application repositories are private, because they hold production code and infrastructure. I'm happy to walk through any of them live, or share code samples on request.

---

## Highlights

- **A family of 5+ apps on one shared platform**: one identity, separate data, and separate billing per app.
- **Live production app** (AlbumHive) with real users, subscriptions, credit-pack purchases and App Store / Google Play releases.
- **AI across the stack**: vision search, document understanding, virtual try-on, text-to-voice, and image-to-video.
- **Full ownership**: product design, React Native frontend, Python API, cloud deploys, CI/CD, payments, store compliance, and OTA updates.
- **Reliability habits**: automated test suites, staged environments (dev, build, prod), rollback plans, and release checklists.

---

## Projects

| | App | What it does | Status |
|---|---|---|---|
| 📸 | **[AlbumHive](#albumhive)** | AI photo and video albums, search, collages, sharing, and an AI Vlog Studio | **Live** on iOS and Android |
| 🗄️ | **[VaultsHive](#vaultshive)** | Smart document vault that classifies files and tracks deadlines | In release |
| 👗 | **[LooksHive](#lookshive)** | Virtual wardrobe and AI outfit try-on | In release |
| 🏟️ | **[SlamHive](#slamhive)** | Sports fan app with fan matching ("Banter") | Independent app |
| 🛋️ | **FurnisHive** | Same platform, aimed at furniture and room design | In development |
| 🌐 | **[HiveApp Technologies site](#company-website)** | Company website and contact API | Live |
| 🧪 | **[Other builds](#other-builds)** | Contract analysis, AI styling, and a healthcare scheduling prototype | Prototypes |

---

## AlbumHive

**Your photos and videos, organized by AI and shared with the people who matter.**

### What it does
- **AI search:** find people, pets, objects and scenes by typing what you remember. It combines face recognition, CLIP image embeddings and object detection (YOLO).
- **Albums and sharing:** shared albums with contributors and invitees, Hive Groups, and private or public share links with slideshow templates.
- **Collage builder:** pick photos with a search box and build a collage, and the shared collage links show likes and comments.
- **AI Vlog Studio:** turn photos and clips into a finished vlog.
  - Per-clip captions with style and colour choices.
  - Choose music, record your own voice, or type a script for an **AI voice-over** with a tone selector (male and female voices).
  - **Premium Finish** sends the vlog through a managed video-editing partner.
- **Animate:** AI image-to-video with credit-based pricing.
- **AI help assistant:** a retrieval-based helper that answers questions about the app.
- **Trust and safety:** reporting, block users, visual moderation on uploads, and an admin review flow.
- **Accounts:** email and password, **Google and Apple sign-in**, MFA, multi-device limits, and an account delete that wipes data across the apps.

### Engineering highlights
- **Resilient uploads:** presigned multipart uploads to Cloudflare R2, then background transcoding, thumbnails and AI indexing on workers driven by Cloud Tasks. HEIC and RAW photos are converted.
- **Billing:** Stripe web checkout, Apple and Google in-app purchases and subscriptions, server-side receipt verification and webhooks, plus a reconcile job for drift.
- **Credit economy:** credit packs priced from a cost model (vendor cost, failure overhead and store-fee margin), with refunds when a job fails.
- **AI provenance:** every AI-generated image and video is stamped with standards-based metadata (IPTC digital-source-type for pictures, container tags for video), without re-encoding the video.
- **Compliance:** App Store and Play review fixes, permission minimisation, privacy declarations and ad-consent handling.
- **Testing:** 355+ automated backend tests.

**Stack:** Expo / React Native (TypeScript) · React web · Flask · MongoDB · Cloudflare R2 · Google Cloud Run, Cloud Tasks, Cloud Scheduler, Secret Manager · Firebase Hosting · Stripe · Twilio · SMTP · Expo Push · GitHub Actions · EAS Build and OTA updates

---

## VaultsHive

**A vault for the paperwork of your life.**

- Upload photos and documents (PDF, Word, Excel, PowerPoint and more) and keep each file in its original format.
- AI indexing combines **OCR**, **CLIP** and an **object detector** to understand each file.
- An LLM classifies each document into **100+ document types** and pulls out the key fields, such as statement period, balances and due dates.
- **Reminders** are created from extracted dates, such as payment due dates and renewals.
- Vault sharing with invitees, groups and credit-pack billing.

**Stack:** Expo / React Native · Flask · MongoDB · R2 · OCR, CLIP and object-detection pipeline · LLM extraction

---

## LooksHive

**Try on your wardrobe without getting dressed.**

- Build a **digital wardrobe** from photos of clothes, with a starter pack of shared items.
- A three-stage AI pipeline: **Analyze → Isolate → Blend**. Items are cut out from their background, and accessories and layers are blended onto your avatar.
- **Looks:** save generated outfits to an AI-Images folder, and search them by text or voice.
- **Shop:** discover products, with affiliate link handling.
- **Fashion Circle:** a group feature for sharing looks with friends.
- Credit packs with quality tiers (Standard, Good, Best).

**Stack:** Expo / React Native · Flask · MongoDB · R2 · generative image APIs · Stripe and in-app purchases

---

## SlamHive

**For sports fans.**

- Follow teams and see scores, highlights and news (TheSportsDB).
- **Banter:** match with other fans, with moderation and cooldown rules.
- Premium subscription through Stripe, Apple and Google, push notifications, and Google / Apple sign-in.
- Built as a **fully independent product**, with its own users, auth, database and delete flow.

**Stack:** Expo / React Native · Flask · MongoDB · R2 · Cloud Run · Expo Push

---

## Company website

**[hiveapptech.com](https://hiveapptech.com)** is a React and Vite site with a small Express API behind it. The Contact form validates input and sends email over SMTP. It runs behind a Cloudflare tunnel.

---

## Other builds

- **Contract analysis app:** contract upload, structured extraction, deadline and obligation tracking, risk scoring, and calendar export. Feature flags control which advanced features are on, and the stack is Expo, React/Vite and Flask.
- **AI styling backend:** a Flask API with a vision-language model service (Qwen 2.5 VL) and an Expo client.
- **Healthcare scheduling prototype (client design draft):** an invite-only scheduling and care-coordination console. It has role-based access, MFA, an inactivity lock and a synthetic-data demo. Built as a clickable prototype ahead of a full build.

---

## Platform architecture

```mermaid
flowchart LR
  subgraph Phones_and_Web["Apps"]
    A[AlbumHive]
    V[VaultsHive]
    L[LooksHive]
    S[SlamHive]
  end

  subgraph API["Per-app Flask APIs on Cloud Run"]
    API1[API + Worker]
  end

  A & V & L --> ID[(Shared identity DB)]
  S --> SID[(Own identity DB)]
  API1 --> DB[(Dedicated MongoDB per app)]
  API1 --> R2[(Dedicated R2 buckets per app)]
  API1 --> Q[Cloud Tasks queues]
  Q --> W[Workers: media, AI, vlog, animate]
  API1 --> P[Stripe · Apple IAP · Google Play]
  API1 --> N[Expo Push · Email · SMS]
```

**Design principles**
- One sign-in across the Hive apps, with separate data and separate subscriptions per app.
- Each app has its own database and storage buckets, and the one shared meter for storage lives in the main app.
- Suspend works per app, and delete works across the family.
- SlamHive stays fully separate.

---

## Delivery and operations

- **Environments:** local, build, dev and production for each app, each with its own database and buckets.
- **CI/CD:** GitHub Actions deploys the API, workers and web on tagged releases, with queue and scheduler setup as part of the pipeline.
- **Mobile releases:** EAS builds for iOS and Android, TestFlight and Play internal testing, and over-the-air updates for JavaScript-only fixes.
- **Release discipline:** written pre-release checklists, rollback commands, smoke tests, and a rule against publishing production updates without explicit sign-off.
- **Security:** secrets in Secret Manager, never in code, plus MFA, token rotation, bot protection on public forms, and moderation on user content.

---

## Tech I work with

**Mobile and web:** React Native · Expo · TypeScript · React · Vite
**Backend:** Python · Flask · Node / Express · REST APIs · background workers
**Data:** MongoDB · SQLite · object storage (Cloudflare R2 / S3)
**Cloud and DevOps:** Google Cloud Run · Cloud Tasks · Cloud Scheduler · Secret Manager · Firebase Hosting · Cloudflare · GitHub Actions · Docker
**AI and ML:** CLIP · YOLO · face recognition · OCR · LLMs and RAG · text-to-speech and speech-to-text · generative image and video APIs
**Payments and platform:** Stripe · Apple in-app purchase · Google Play Billing · App Store and Play compliance · push notifications · OAuth (Google and Apple)

---

## Get in touch

📫 **[pranit.srivastava41@gmail.com]** · 💼 **[https://www.linkedin.com/in/pranit-srivastava-2322052a5/]** · 🌐 **[hiveapptech.com](https://hiveapptech.com)**

*Application source is private. Walkthroughs and code samples on request.*
