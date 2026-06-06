# Pitch2Pitch Book — Architecture & Specification Document

> **Version:** 2.0  
> **Date:** 2026-06-07  
> **Status:** Draft for Hackathon MVP — Lovable Implementation Ready  
> **Repository:** pitch2pitch.book  
> **Target Platform:** Lovable (Supabase + Next.js)  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Overview](#2-product-overview)
3. [User Roles & Personas](#3-user-roles--personas)
4. [System Architecture](#4-system-architecture)
5. [Module Specifications](#5-module-specifications)
6. [Data Model](#6-data-model)
7. [API Specification](#7-api-specification)
8. [UI/UX Specifications](#8-uiux-specifications)
9. [Technology Stack](#9-technology-stack)
10. [Deployment & Infrastructure](#10-deployment--infrastructure)
11. [Implementation Phases](#11-implementation-phases)
12. [Security & Privacy](#12-security--privacy)
13. [Appendices](#13-appendices)

---

## 1. Executive Summary

**Pitch2Pitch Book** is a unified web platform that replaces multiple disjointed tools currently used during Pitch2Pitch events (timers, AhaSlides, paper ballots, manual diplomas) with a single cohesive experience — both **live during the event** and **as a persistent startup directory/community** between events.

The platform serves three primary purposes:
1. **Event Mode:** Real-time tools for the live event (timer, voting, wheel, slides).
2. **The Book:** A searchable, persistent directory of all startups that have pitched.
3. **Community Hub:** Registration, applications, networking, and investor matching.

---

## 2. Product Overview

### 2.1 Core Value Propositions

| Stakeholder | Problem Solved |
|-------------|---------------|
| **Organizers** (Елена, Ивайло) | Single control panel for everything during the event — no more juggling timer apps, AhaSlides, and manual processes. |
| **Startups / Founders** | One place to register, pitch, get recorded, archived, and connected with investors/mentors. |
| **Jury** | Quick 3-button scoring interface (Идея / Изпълнение / Пич) during Q&A. |
| **Audience** | Scan QR → vote instantly without registration → see live results → enter prize wheel. |
| **Investors / Mentors** | Discover startups, filter by criteria, request meetings via "Investor Match" button. |

### 2.2 Feature Summary (Consolidated)

| # | Feature | Module | Description |
|---|---------|--------|-------------|
| 1 | Visual Timer | Event Mode | Large color-coded timer (Green 0-40s → Yellow 40-55s → Red 55-60s). Small corner timer when slides are shown. Audio cues at 50s and 60s. |
| 2 | Slide Display | Event Mode | Auto-show uploaded slides fullscreen. Fallback: branded screen with startup name + episode info. |
| 3 | Audience Voting | Event Mode | Live bar chart / graph visible on main screen during jury Q&A (5 min). No registration required — scan QR. |
| 4 | Jury Scoring | Event Mode | Minimal mobile interface with exactly 3 buttons: Идея, Изпълнение, Пич. |
| 5 | Digital Wheel of Fortune | Event Mode | Interactive spinning wheel with names of all voters. Winner announced on main screen with confetti. |
| 6 | Icebreaker Question | Event Mode | Rotating fun/business question displayed before event starts. |
| 7 | Countdown Widget | Event Mode | Counts down to next 11th of the month. |
| 8 | Digital Diploma | Event Mode | Auto-generated certificate for winner — shareable on LinkedIn. |
| 9 | Networking Board | Community | "Имам нужда от... / Предлагам..." digital blackboard accessible from phones during/after event. |
| 10 | Application Form | Community | Startup application form for next 11th event. |
| 11 | FAQ Section | Community | Frequently asked questions for founders (rules: 1 min, 1 slide, jury). |
| 12 | Pitch Dictionary | Community | List of all project names with links to their sites — active during event. |
| 13 | LinkedIn Auto-Connect | Community | QR code linking to LinkedIn profiles of all presenters from an episode. |
| 14 | Historical Leaderboard | Book | Chronological archive of winners by month (every 11th). |
| 15 | Video Archive | Book | Recordings of each presentation + full event stream, archived per episode. All videos are streamed live via YouTube Live; only YouTube video URLs/IDs are stored in the DB — no large files hosted on the platform. |
| 16 | Startup Profiles | Book | Each startup has a profile: 1 slide, video, contacts, description, active links. |
| 17 | Investor Match Notifier | Community | "Искам среща" button → auto-sends intro email between investor and founder. |
| 18 | Digital Voucher Generator | Event Mode | Auto-generates digital voucher for winner (email/Viber). Physical card still presented on stage. |
| 19 | User Registration | Community | Open registration for founders, investors, mentors. Public content accessible without login. |
| 20 | Admin Control Panel | Admin | Central dashboard: manage episodes, startups, voting, timer, wheel, slides, applications. |
| 21 | Live Chat | Community | Real-time chat for all registered users. Global chat room, episode-specific rooms. Emoji picker, in-app notification bell for new messages, message history. Powered by Supabase Realtime. |

---

## 3. User Roles & Personas

### 3.1 Role Definitions

```mermaid
graph TD
    A[Visitor / Anonymous] -->|Scans QR| B[Event Attendee View]
    C[Startup Founder] -->|Registers| D[Founder Dashboard]
    E[Jury Member] -->|Logs in| F[Jury Scoring Panel]
    G[Investor / Mentor] -->|Registers| G[Investor Dashboard]
    H[Organizer / Admin] -->|Logs in| I[Admin Control Panel]
    B -->|Votes + Name/Email| J[Voter Record]
    J -->|Enters Wheel| K[Prize Wheel]
    D -->|Submits Application| L[Application Queue]
    L -->|Approved by Admin| M[Episode Roster]
    I -->|Manages Everything| N[Live Event Control]
```

| Role | Authentication | Key Actions |
|------|---------------|-------------|
| **Visitor** | None | Browse Book, watch videos, view profiles, scan QR for event tools |
| **Attendee (Event)** | None (Name + Email only) | Vote live, enter prize wheel, use networking board |
| **Founder** | Email / OAuth | Register startup, upload slides/video, apply for episodes, receive contacts |
| **Jury Member** | Email / OAuth | Score startups during Q&A, view live results |
| **Investor / Mentor** | Email / OAuth | Browse startups, filter by criteria, request meetings ("Искам среща") |
| **Organizer / Admin** | Email + 2FA | Control event, manage episodes, approve applications, generate diplomas |

---

## 4. System Architecture

### 4.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Main Website<br/>Next.js SSR]
        B[Event Mode - Stage View<br/>Fullscreen Kiosk]
        C[Attendee Mobile View<br/>QR Access]
        D[Admin Panel<br/>Control Room]
        E[Jury Panel<br/>Mobile]
        CH[Live Chat Widget<br/>All Registered Users]
    end

    subgraph "API Layer"
        F[REST API<br/>Next.js API Routes / Supabase Edge Functions]
        G[Supabase Realtime<br/>WebSocket Channels]
    end

    subgraph "Services"
        H[Supabase Auth<br/>OAuth + Magic Links]
        I[Voting Engine]
        J[YouTube Live API<br/>Stream & VOD Links]
        K[Resend<br/>Email Service]
        L[Document Generator<br/>@react-pdf/renderer]
    end

    subgraph "Supabase Backend"
        M[(PostgreSQL<br/>Supabase DB)]
        N[Supabase Realtime<br/>Chat + Live Events]
        O[Supabase Storage<br/>Slides + PDFs]
    end

    A --> F
    B --> F
    C --> F
    D --> F
    E --> F
    CH --> G
    F --> G
    F --> H
    F --> I
    F --> K
    F --> L
    H --> M
    I --> M
    I --> N
    CH --> N
    J --> M
    K --> M
    L --> M
    F --> M
```

### 4.2 Architecture Principles

1. **Public-first:** All content (profiles, videos, leaderboards) is publicly accessible without authentication.
2. **Real-time by default:** Event Mode requires WebSocket connections for live voting, timer sync, and wheel spinning.
3. **Mobile-responsive:** Every view works on mobile; Event Mode Stage View is optimized for fullscreen 16:9 displays.
4. **Modular:** Each feature is a self-contained module that can be developed independently.
5. **Hackathon-friendly:** MVP uses managed services to minimize infrastructure complexity.

---

## 5. Module Specifications

### 5.1 Module: Event Mode (Live)

#### 5.1.1 Stage View (Main Screen)

**Purpose:** Displayed on the large screen in the venue. Controlled by Admin.

**States:**

| State | Description | Trigger |
|-------|-------------|---------|
| `IDLE` | Icebreaker question + Countdown widget | Default / Admin: "Пусни Icebreaker" |
| `PITCHING` | Startup slide (fullscreen) or branded screen + 1-min timer (corner or center) | Admin: "Зареди Стартъп X → Старт Пич" |
| `Q&A` | 5-min timer + Live audience voting bar chart | Admin: "Старт Въпроси" |
| `RESULTS` | Final scores for current startup | Auto after Q&A timer ends |
| `WINNER_ANNOUNCEMENT` | Winner name with confetti animation | Admin: "Обяви Победителя" |
| `WHEEL` | Spinning wheel of fortune | Admin: "Завърти Колелото" |
| `NETWORKING` | LinkedIn Auto-Connect + Networking Board | Admin: "Отвори Нетуъркинг" |

**Timer Logic:**

```typescript
type TimerColor = 'green' | 'yellow' | 'red';

interface TimerConfig {
  duration: number;        // seconds
  colorZones: {
    green: [0, 40];        // 0-40s
    yellow: [40, 55];      // 40-55s
    red: [55, 60];         // 55-60s
  };
  audioCues: {
    at50: '/audio/cue-50.mp3';   // discreet "дзън"
    at60: '/audio/cue-60.mp3';   // definitive end sound
  };
}

// Q&A Timer
interface QATimerConfig {
  duration: 300; // 5 minutes in seconds
  warningAt: 60; // show warning at 60s remaining
}
```

**Slide Display Logic:**

```typescript
function getStageView(startup: Startup): StageViewState {
  if (startup.hasPresentation) {
    return {
      mode: 'SLIDE',
      slideUrl: startup.presentationUrl,
      timerPosition: 'corner',
      timerSize: 'small'
    };
  } else {
    return {
      mode: 'BRANDED',
      title: `Pitch2Pitch Сезон ${season}, Еп. ${episode}`,
      subtitle: startup.name,
      timerPosition: 'center',
      timerSize: 'large'
    };
  }
}
```

#### 5.1.2 Audience Voting (Live Bar Chart)

**Flow:**

```mermaid
sequenceDiagram
    participant A as Attendee Phone
    participant W as WebSocket
    participant S as Server
    participant D as Database
    participant E as Stage View

    A->>W: Connect via QR
    W->>S: Register voter (name + email)
    S->>D: Store voter record
    loop Per startup
        A->>W: Vote (1-10 scale)
        W->>S: Receive vote
        S->>D: Aggregate votes
        S->>E: Push live bar chart update
    end
    E->>A: Display live results on main screen
```

**Data Structure:**

```typescript
interface Vote {
  id: string;
  voterId: string;
  startupId: string;
  episodeId: string;
  scores: {
    idea: number;      // Jury: 1-10
    execution: number; // Jury: 1-10
    pitch: number;     // Jury: 1-10
    audience: number;  // Audience: 1-10
  };
  createdAt: Date;
}

interface LiveVoteAggregate {
  startupId: string;
  startupName: string;
  audienceScore: number;       // Average of all audience votes
  audienceVoteCount: number;   // Total votes received
  juryScores: {
    idea: number[];            // Array of jury scores
    execution: number[];
    pitch: number[];
  };
}
```

#### 5.1.3 Jury Scoring Panel

**Interface:** Exactly 3 buttons per startup, displayed on mobile.

```
┌─────────────────────────────┐
│  Jury Score: [Startup Name] │
│                             │
│   [Идея: ⭐⭐⭐⭐⭐]        │
│   [Изпълнение: ⭐⭐⭐⭐⭐]   │
│   [Пич: ⭐⭐⭐⭐⭐]          │
│                             │
│         [Submit All]        │
└─────────────────────────────┘
```

- Each button is a 5-star rating (1-5).
- Single tap to rate, tap again to adjust.
- "Submit All" sends all three scores at once.

#### 5.1.4 Digital Wheel of Fortune

**Voter Eligibility:** Must have voted AND provided Name + Email during the event.

**Wheel Configuration:**

```typescript
interface WheelConfig {
  segmentCount: number;          // = number of eligible voters
  segments: Voter[];             // Names of all eligible voters
  spinDuration: number;          // ms (e.g., 5000)
  easing: 'ease-out-cubic';    // Deceleration curve
  winnerSelected: boolean;       // Determined server-side before spin
  winnerVoterId: string;         // Pre-determined winner ID
}
```

**Frontend Implementation:**

- Canvas-based 2D wheel (or CSS conic-gradient approach).
- Names displayed on segments.
- Server determines winner via random selection from eligible voters.
- Animation runs client-side with server-synced endpoint.
- Confetti animation on stop (canvas-confetti library).

**Backend Winner Selection:**

```typescript
async function selectWheelWinner(voterIds: string[]): Promise<Voter> {
  const randomIndex = Math.floor(Math.random() * voterIds.length);
  const winnerId = voterIds[randomIndex];
  const winner = await db.voters.findUnique({ where: { id: winnerId } });
  
  // Store for audit trail
  await db.wheelDraws.create({
    data: {
      episodeId,
      winnerId,
      totalParticipants: voterIds.length,
      drawnAt: new Date()
    }
  });
  
  return winner;
}
```

---

### 5.2 Module: The Book (Persistent Directory)

#### 5.2.1 Episode Archive Page

**URL Pattern:** `/seasons/:season/episodes/:episode`

**Page Structure:**

```
┌──────────────────────────────────────────────┐
│  Pitch2Pitch Сезон 6, Епизод 3               │
│  📅 11 Юни 2026                              │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │    [YouTube Embed — Full Recording]    │  │
│  │    (YouTube Live URL stored in DB)     │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  Присъстващи Стартапи:                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │ Startup 1│ │ Startup 2│ │ Startup 3│ ... │
│  │ [View]   │ │ [View]   │ │ [View]   │     │
│  └──────────┘ └──────────┘ └──────────┘     │
│                                              │
│  🏆 Победител: Startup X                     │
│  📊 Гласуване на публиката (графика)          │
│                                              │
│  🔗 LinkedIn Auto-Connect [QR Code]          │
└──────────────────────────────────────────────┘
```

> **YouTube Live flow:** During the event, the admin pastes the YouTube Live stream URL into the Admin Panel. The platform stores the `youtubeVideoId` and `youtubeLiveUrl` in the `Video` table and embeds the live stream on the episode page in real-time. After the event ends, the same YouTube URL automatically becomes the VOD recording — no additional processing needed.

#### 5.2.2 Startup Profile Page

**URL Pattern:** `/startups/:startupId`

**Profile Structure:**

```
┌──────────────────────────────────────────────┐
│  [Startup Logo]  Startup Name                │
│                                              │
│  📝 Кратко описание (elevator pitch)         │
│  ─────────────────────────────────────────   │
│  Detailed description...                     │
│                                              │
│  🎬 Видео от пича                            │
│  [YouTube Embed — 1 min pitch + 5 min Q&A]  │
│                                              │
│  📊 Презентация                              │
│  [Slide Deck Viewer / Download PDF]          │
│                                              │
│  🏆 Резултати от събитието                    │
│  Jury: Идея X/5 | Изпълнение X/5 | Пич X/5  │
│  Публика: X/10 (X гласа)                     │
│                                              │
│  👥 Екип                                     │
│  - Име, Роля, LinkedIn                       │
│  - Име, Роля, LinkedIn                       │
│                                              │
│  📧 Контакти                                 │
│  [Имейл] [Уебсайт] [LinkedIn] [GitHub]       │
│                                              │
│  💼 Investor Match: [Искам среща]            │
└──────────────────────────────────────────────┘
```

#### 5.2.3 Historical Leaderboard

**URL Pattern:** `/leaderboard`

| Сезон | Епизод | Дата | Победител | Стартапи |
|-------|--------|------|-----------|----------|
| 6 | 3 | 2026-06-11 | Startup X | A, B, C, D, E, F |
| 6 | 2 | 2026-05-11 | Startup Y | G, H, I, J, K, L |
| 6 | 1 | 2026-04-11 | Startup Z | M, N, O, P, Q, R |
| 5 | 4 | 2026-03-11 | Startup W | S, T, U, V, W, X |

---

### 5.3 Module: Community Hub

#### 5.3.1 Networking Board ("Имам нужда от... / Предлагам...")

**Features:**
- Anonymous or named posts.
- Categories: Търся / Предлагам.
- Filterable by category, keyword, date.
- Visible during event on attendee phones AND optionally on main screen (admin-controlled).
- Persists after event.

```typescript
interface NetworkingPost {
  id: string;
  authorName: string | null;    // null = anonymous
  authorEmail: string | null;   // null = anonymous
  type: 'TARSA' | 'PREDLAGAM';
  category: string;              // e.g., "Технология", "Маркетинг", "Инвестиция"
  content: string;               // Max 280 chars
  episodeId: string | null;      // null = general (not event-specific)
  createdAt: Date;
  updatedAt: Date;
}
```

#### 5.3.2 Application Form

**URL Pattern:** `/apply`

**Form Fields:**

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| Startup Name | text | ✅ | Min 2 chars |
| Tagline | text | ✅ | Max 100 chars |
| Description | textarea | ✅ | Max 2000 chars |
| Industry | select | ✅ | From predefined list |
| Stage | select | ✅ | Idea / MVP / Revenue / Scaling |
| Team Size | number | ✅ | 1-50 |
| Founder Name | text | ✅ | Min 2 chars |
| Founder Email | email | ✅ | Valid email |
| Founder Phone | tel | ❌ | Bulgarian format |
| Website | url | ❌ | Valid URL |
| LinkedIn | url | ❌ | Valid URL |
| Pitch Deck | file (PDF) | ❌ | Max 10MB |
| Video URL | url | ❌ | YouTube/Vimeo link |
| Why Pitch2Pitch? | textarea | ✅ | Max 500 chars |

#### 5.3.3 Investor Match ("Искам среща")

**Flow:**

```mermaid
sequenceDiagram
    participant I as Investor
    participant S as Server
    participant F as Founder
    participant E as Email Service

    I->>S: Click "Искам среща" + message
    S->>F: Send email notification
    F->>E: Auto-reply with intro
    E->>I: "Founder X received your request. Here's their contact."
```

**Email Template:**

```
Subject: Pitch2Pitch — Среща с [Startup Name]

Здравейте,

[Investor Name] иска да се свърже с вас чрез Pitch2Pitch Book.

Стартъп: [Startup Name]
Индустрия: [Industry]
Съобщение: "[Message]"

Отговорете на този имейл или се свържете директно:
[Founder Email] | [Founder Phone]

—
Pitch2Pitch Book — Връзките започват тук.
```

---

### 5.4 Module: Admin Control Panel

#### 5.4.1 Admin Dashboard Structure

```
┌─────────────────────────────────────────────────────┐
│  🎛️ Pitch2Pitch Control Room                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─ Подготовка ─────────────────────────────────┐  │
│  │                                               │  │
│  │  📋 Кандидати за следващ епизод              │  │
│  │  [Approve] [Reject] [View Profile]           │  │
│  │                                               │  │
│  │  🎬 Конструктор на Епизод                     │  │
│  │  Избери стартъпи: [✓ Startup A] [✓ Startup B]│  │
│  │  Ред на пич: 1. A → 2. B → 3. C ...        │  │
│  │  [Запази Епизод]                              │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌─ На Живо ───────────────────────────────────┐  │
│  │                                               │  │
│  │  Текущ статус: [IDLE]                        │  │
│  │                                               │  │
│  │  [🎯 Зареди Стартъп X]                       │  │
│  │  [▶️ Старт Пич (1 мин)]                      │  │
│  │  [▶️ Старт Въпроси (5 мин)]                  │  │
│  │  [📊 Покажи Резултати]                       │  │
│  │  [🎡 Завърти Колелото]                       │  │
│  │  [🏆 Обяви Победителя]                       │  │
│  │  [🔗 Отвори Нетуъркинг]                      │  │
│  │                                               │  │
│  │  Текущ стартъп: [Startup Name]               │  │
│  │  Гласове дотога: [142]                       │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌─ След Събитието ───────────────────────────┐   │
│  │                                              │   │
│  │  [📧 Генерирай Дипломи]                     │   │
│  │  [🎫 Генерирай Ваучер]                      │   │
│  │  [📹 Обработи Видео Архив]                  │   │
│  │  [📊 Експортирай Резултати (CSV)]           │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌─ Управление ───────────────────────────────┐   │
│  │                                              │   │
│  │  👥 Управление на Потребители                │   │
│  │  📊 Статистики на Събитието                  │   │
│  │  ⚙️ Настройки на Платформата                 │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

#### 5.4.2 Admin Actions (API Endpoints)

| Action | Method | Endpoint | Description |
|--------|--------|----------|-------------|
| Load Startup | `GET` | `/api/admin/startups/:id/load` | Push startup to stage view |
| Start Pitch Timer | `POST` | `/api/admin/timer/start` | Begin 1-min pitch timer |
| Start Q&A Timer | `POST` | `/api/admin/timer/qa-start` | Begin 5-min Q&A timer |
| End Episode | `POST` | `/api/admin/episode/end` | Finalize current episode |
| Spin Wheel | `POST` | `/api/admin/wheel/spin` | Trigger wheel spin animation |
| Announce Winner | `POST` | `/api/admin/winner/announce` | Show winner with confetti |
| Generate Diploma | `POST` | `/api/admin/diploma/generate` | Create PDF certificate |
| Generate Voucher | `POST` | `/api/admin/voucher/generate` | Create digital voucher |
| Approve Application | `POST` | `/api/admin/approve/:id` | Approve startup application |
| Reject Application | `POST` | `/api/admin/reject/:id` | Reject startup application |
| Manage Episode | `PUT` | `/api/admin/episodes/:id` | Update episode roster |
| **Set YouTube Live URL** | `PUT` | `/api/admin/episodes/:id/youtube` | Save YouTube Live URL + Video ID for episode |

---

### 5.5 Module: Live Chat

#### 5.5.1 Overview

Real-time chat for all **registered users** (Founders, Investors, Jury, Admins). Anonymous visitors can read public profiles and the Book, but **cannot access chat**. Powered entirely by **Supabase Realtime** — no separate WebSocket server.

**Chat Rooms:**

| Room | When Created | Who Can Join |
|------|-------------|--------------|
| **Global Chat** | Seeded at project creation (1 permanent room) | All registered users |
| **Episode Chat** | Auto-created when an Episode is created | All registered users; linked to the episode page |
| **Direct Message** | Post-MVP | Two specific registered users |

#### 5.5.2 Chat UI Component

```
┌────────────────────────────────────────────────┐
│  💬 Общ Чат                    🔔 [3]          │
├────────────────────────────────────────────────┤
│                                                │
│  [Avatar] Ивайло Атанасов      10:45 am        │
│  Добре дошли на Pitch2Pitch! 🎉                 │
│                                                │
│  [Avatar] Елена Димитрова      10:46 am        │
│  Готови ли сте за пичовете? 🚀                  │
│                                                │
│  [Avatar] You                  10:47 am        │
│  Да! Много интересни стартъпи тази вечер 💡    │
│                                                │
│  ─────────────── Today ───────────────         │
│                                                │
│  [Avatar] Стартъп X Founder    11:02 am        │
│  Благодаря за подкрепата! 🙏                    │
│                                                │
├────────────────────────────────────────────────┤
│  [😊] [Type a message...            ] [Send]   │
└────────────────────────────────────────────────┘
```

**Features:**
- **Emoji picker:** Full emoji picker (e.g., `emoji-picker-react` library). Emoji stored as standard Unicode in the `content` field — no special handling required.
- **Real-time delivery:** Messages appear instantly via Supabase Realtime `postgres_changes` on the `ChatMessage` table.
- **Message history:** Last 50 messages loaded on room open. Infinite scroll upward for older messages (paginated API).
- **Timestamps:** Displayed relative (e.g., "2 min ago") and absolute on hover.
- **Author info:** Name + avatar shown. Links to user profile if public.
- **Delete own message:** Users can delete their own messages. Admins can delete any message.

#### 5.5.3 In-App Notifications

```typescript
// Notification trigger examples

// When a new chat message arrives in a room the user is subscribed to
// but is NOT currently viewing that room:
await createNotification({
  userId: subscribedUser.id,
  type: 'NEW_MESSAGE',
  title: `${authorName} in ${roomName}`,
  body: messageContent.slice(0, 80) + (messageContent.length > 80 ? '...' : ''),
  relatedId: roomId,
  relatedUrl: `/chat/${roomId}`
});

// When an investor sends "Искам среща":
await createNotification({
  userId: founderUserId,
  type: 'INVESTOR_REQUEST',
  title: 'Нова заявка за среща',
  body: `${investorName} иска да се свърже с ${startupName}`,
  relatedId: investorRequestId,
  relatedUrl: `/dashboard/requests`
});

// When an episode is about to start (5 min warning):
await createNotification({
  userId: allRegisteredUsers,  // broadcast
  type: 'EPISODE_STARTING',
  title: 'Pitch2Pitch започва!',
  body: 'Епизодът стартира след 5 минути. Влезте сега.',
  relatedUrl: `/live`
});
```

**Notification Bell UI:**

```
┌─────────────────────────────────────────┐
│  🔔 [3]  ← red badge with unread count  │
├─────────────────────────────────────────┤
│  Notifications                   [✓ All]│
│  ─────────────────────────────────────  │
│  💬 Ивайло в Общ Чат      2 min ago     │
│     "Готови ли сте за пичовете? 🚀"     │
│  ─────────────────────────────────────  │
│  📩 Нова заявка за среща  5 min ago     │
│     "Investor X иска среща с Startup Y" │
│  ─────────────────────────────────────  │
│  🎬 Епизодът стартира след 5 мин        │
└─────────────────────────────────────────┘
```

#### 5.5.4 Supabase Row Level Security (RLS) for Chat

```sql
-- Only authenticated users can read chat messages
CREATE POLICY "Authenticated users can read messages"
ON "ChatMessage" FOR SELECT
USING (auth.role() = 'authenticated');

-- Users can only insert their own messages
CREATE POLICY "Users insert own messages"
ON "ChatMessage" FOR INSERT
WITH CHECK (auth.uid()::text = "authorId");

-- Users can only delete their own messages; admins can delete any
CREATE POLICY "Users delete own messages"
ON "ChatMessage" FOR DELETE
USING (
  auth.uid()::text = "authorId"
  OR EXISTS (
    SELECT 1 FROM "User"
    WHERE id = auth.uid()::text AND role = 'ADMIN'
  )
);

-- Users can only read their own notifications
CREATE POLICY "Users read own notifications"
ON "Notification" FOR SELECT
USING (auth.uid()::text = "userId");
```

---

### 6.1 Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ STARTUP : owns
    USER ||--o{ VOTE : casts
    USER ||--o{ NETWORKING_POST : creates
    USER ||--o{ APPLICATION : submits
    USER ||--o{ INVESTOR_REQUEST : sends
    USER ||--o{ CHAT_MESSAGE : writes
    USER ||--o{ NOTIFICATION : receives
    STARTUP ||--o{ SLIDE : has
    STARTUP ||--o{ VIDEO : has
    STARTUP ||--o{ SCORE : receives
    EPISODE ||--o{ STARTUP : features
    EPISODE ||--o{ VOTE : collects
    EPISODE ||--o{ WINNER : produces
    EPISODE ||--o{ CHAT_ROOM : has
    SEASON ||--o{ EPISODE : contains
    JURY_MEMBER ||--o{ SCORE : gives
    CHAT_ROOM ||--o{ CHAT_MESSAGE : contains

    USER {
        uuid id PK
        string name
        string email
        string role
        string password_hash
        datetime created_at
        datetime updated_at
    }

    STARTUP {
        uuid id PK
        string name
        string tagline
        text description
        string industry
        string stage
        int team_size
        string website
        string linkedin
        uuid founder_id FK
        datetime created_at
        datetime updated_at
    }

    EPISODE {
        uuid id PK
        uuid season_id FK
        int episode_number
        date event_date
        uuid[] startup_ids
        uuid winner_id
        string status
        datetime created_at
    }

    SEASON {
        uuid id PK
        int season_number
        date start_date
        date end_date
        int total_episodes
    }

    VOTE {
        uuid id PK
        uuid voter_id FK
        uuid startup_id FK
        uuid episode_id FK
        int audience_score
        datetime created_at
    }

    SCORE {
        uuid id PK
        uuid jury_member_id FK
        uuid startup_id FK
        uuid episode_id FK
        int idea_score
        int execution_score
        int pitch_score
        datetime created_at
    }

    SLIDE {
        uuid id PK
        uuid startup_id FK
        string file_url
        int slide_number
        datetime uploaded_at
    }

    VIDEO {
        uuid id PK
        uuid startup_id FK
        uuid episode_id FK
        string youtube_video_id
        string youtube_url
        string youtube_live_url
        string thumbnail_url
        int duration_seconds
        boolean is_live
        datetime published_at
    }

    NETWORKING_POST {
        uuid id PK
        string author_name
        string author_email
        string type
        string category
        text content
        uuid episode_id FK
        datetime created_at
    }

    APPLICATION {
        uuid id PK
        uuid user_id FK
        string startup_name
        string tagline
        text description
        string industry
        string stage
        int team_size
        string founder_name
        string founder_email
        string founder_phone
        string website
        string linkedin
        string pitch_deck_url
        string video_url
        text why_pitch2pitch
        string status
        datetime created_at
    }

    INVESTOR_REQUEST {
        uuid id PK
        uuid investor_id FK
        uuid startup_id FK
        text message
        string status
        datetime created_at
    }

    WINNER {
        uuid id PK
        uuid episode_id FK
        uuid voter_id FK
        string winner_name
        string winner_email
        datetime drawn_at
    }

    DIPLOMA {
        uuid id PK
        uuid startup_id FK
        uuid episode_id FK
        string certificate_url
        datetime generated_at
    }

    VOUCHER {
        uuid id PK
        uuid startup_id FK
        uuid episode_id FK
        decimal amount
        string voucher_code
        string delivery_method
        string status
        datetime sent_at
    }

    CHAT_ROOM {
        uuid id PK
        string name
        string type
        uuid episode_id FK
        datetime created_at
    }

    CHAT_MESSAGE {
        uuid id PK
        uuid room_id FK
        uuid author_id FK
        string author_name
        string author_avatar
        text content
        datetime created_at
        datetime updated_at
    }

    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        string type
        string title
        string body
        boolean is_read
        string related_id
        string related_url
        datetime created_at
    }
```

### 6.2 Database Schema (Prisma-style)

```prisma
// schemas/prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  VISITOR
  FOUNDER
  JURY
  INVESTOR
  MENTOR
  ADMIN
}

enum EpisodeStatus {
  IDLE
  PREPARING
  LIVE
  FINISHED
}

model User {
  id           String   @id @default(uuid())
  name         String
  email        String   @unique
  passwordHash String?
  role         UserRole @default(VISITOR)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  ownedStartups     Startup[]      @relation("StartupFounder")
  votes             Vote[]
  networkingPosts   NetworkingPost[]
  applications      Application[]
  investorRequests  InvestorRequest[] @relation("InvestorRequests")
  juryScores        Score[]
  wheelWinner       Winner?        @relation("WheelWinner")

  @@index([email])
  @@index([role])
}

model Startup {
  id          String    @id @default(uuid())
  name        String
  tagline     String
  description String
  industry    String
  stage       String    // Idea, MVP, Revenue, Scaling
  teamSize    Int
  website     String?
  linkedin    String?
  github      String?
  founderId   String
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  founder     User      @relation("StartupFounder", fields: [founderId], references: [id])
  slides      Slide[]
  videos      Video[]
  scores      Score[]
  votes       Vote[]
  episodes    EpisodeStartup[]
  winner      Winner?   @relation("StartupWinner")
  diplomas    Diploma[]
  vouchers    Voucher[]
  investorRequests InvestorRequest[] @relation("StartupReceives")

  @@index([name])
  @@index([industry])
}

model Season {
  id               String       @id @default(uuid())
  seasonNumber     Int          @unique
  startDate        DateTime
  endDate          DateTime?
  totalEpisodes    Int          @default(0)

  episodes         Episode[]
}

model Episode {
  id            String           @id @default(uuid())
  seasonId      String
  episodeNumber Int              @unique
  eventDate     DateTime
  startupIds    String[]         // Array of startup IDs
  winnerId      String?
  status        EpisodeStatus    @default(IDLE)
  createdAt     DateTime         @default(now())

  season        Season           @relation(fields: [seasonId], references: [id])
  winnerStartup Startup?         @relation("EpisodeWinner", fields: [winnerId], references: [id])
  votes         Vote[]
  scores        Score[]
  videos        Video[]
  winners       Winner[]
  diplomas      Diploma[]
  vouchers      Voucher[]

  @@index([eventDate])
  @@index([status])
}

model EpisodeStartup {
  id            String   @id @default(uuid())
  episodeId     String
  startupId     String
  pitchOrder    Int      // Order of presentation (1-6)

  episode       Episode  @relation(fields: [episodeId], references: [id])
  startup       Startup  @relation(fields: [startupId], references: [id])

  @@unique([episodeId, startupId])
}

model Vote {
  id          String   @id @default(uuid())
  voterId     String
  voterName   String   // Stored for audit even if anonymous
  voterEmail  String?
  startupId   String
  episodeId   String
  audienceScore Int    // 1-10
  createdAt   DateTime @default(now())

  @@index([episodeId])
  @@index([startupId])
}

model Score {
  id            String   @id @default(uuid())
  juryMemberId  String
  startupId     String
  episodeId     String
  ideaScore     Int      // 1-5
  executionScore Int     // 1-5
  pitchScore    Int      // 1-5
  createdAt     DateTime @default(now())

  @@index([episodeId])
}

model Slide {
  id          String   @id @default(uuid())
  startupId   String
  fileUrl     String
  slideNumber Int
  uploadedAt  DateTime @default(now())

  @@index([startupId])
}

// Videos: only YouTube links stored — no large files in DB
model Video {
  id              String    @id @default(uuid())
  startupId       String?
  episodeId       String?
  youtubeVideoId  String?   // YouTube video ID (e.g., "dQw4w9WgXcQ")
  youtubeUrl      String?   // Full YouTube watch URL
  youtubeLiveUrl  String?   // YouTube Live stream URL (during live event)
  thumbnailUrl    String?   // YouTube auto-generated thumbnail URL
  title           String?   // Video title
  durationSeconds Int?
  isLive          Boolean   @default(false)
  publishedAt     DateTime?

  @@index([episodeId])
  @@index([startupId])
}

model NetworkingPost {
  id           String   @id @default(uuid())
  authorName   String?
  authorEmail  String?
  type         String   // "TARSA" or "PREDLAGAM"
  category     String
  content      String   // Max 280 chars
  episodeId    String?
  createdAt    DateTime @default(now())

  @@index([episodeId])
  @@index([category])
}

model Application {
  id                String       @id @default(uuid())
  userId            String?
  startupName       String
  tagline           String
  description       String
  industry          String
  stage             String
  teamSize          Int
  founderName       String
  founderEmail      String
  founderPhone      String?
  website           String?
  linkedin          String?
  pitchDeckUrl      String?
  videoUrl          String?
  whyPitch2pitch    String
  status            String       @default("PENDING") // PENDING, APPROVED, REJECTED
  createdAt         DateTime     @default(now())
  reviewedAt        DateTime?

  @@index([status])
  @@index([founderEmail])
}

model InvestorRequest {
  id          String   @id @default(uuid())
  investorId  String
  startupId   String
  message     String
  status      String   @default("SENT") // SENT, ACCEPTED, REJECTED
  createdAt   DateTime @default(now())

  investor    User     @relation("InvestorRequests", fields: [investorId], references: [id])
  startup     Startup  @relation("StartupReceives", fields: [startupId], references: [id])

  @@index([startupId])
  @@index([status])
}

model Winner {
  id          String   @id @default(uuid())
  episodeId   String
  voterId     String?
  winnerName  String
  winnerEmail String?
  drawnAt     DateTime @default(now())

  episode     Episode  @relation("EpisodeWinner", fields: [episodeId], references: [id])
  voter       User?    @relation("WheelWinner", fields: [voterId], references: [id])
  startupId   String?
  startupName String?

  @@index([episodeId])
}

model Diploma {
  id            String   @id @default(uuid())
  startupId     String
  episodeId     String
  certificateUrl String
  generatedAt   DateTime @default(now())

  @@index([startupId])
}

model Voucher {
  id              String    @id @default(uuid())
  startupId       String
  episodeId       String
  amount          Decimal
  voucherCode     String    @unique
  deliveryMethod  String    // EMAIL, VIBER
  status          String    @default("PENDING") // PENDING, SENT
  sentAt          DateTime?
  createdAt       DateTime  @default(now())

  @@index([startupId])
}

// ─── Live Chat ───────────────────────────────────────────

enum ChatRoomType {
  GLOBAL     // Single global community chat
  EPISODE    // Chat tied to a specific episode
  DIRECT     // 1-on-1 between two registered users (post-MVP)
}

model ChatRoom {
  id          String       @id @default(uuid())
  name        String       // e.g., "Community", "Episode 3 — Live"
  type        ChatRoomType @default(GLOBAL)
  episodeId   String?      // Set when type = EPISODE
  createdAt   DateTime     @default(now())

  messages    ChatMessage[]

  @@index([type])
  @@index([episodeId])
}

model ChatMessage {
  id           String   @id @default(uuid())
  roomId       String
  authorId     String   // references User.id
  authorName   String   // Denormalized for display performance
  authorAvatar String?  // Avatar URL
  content      String   // Max 500 chars; emoji characters stored as-is (Unicode)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  room         ChatRoom @relation(fields: [roomId], references: [id], onDelete: Cascade)

  @@index([roomId])
  @@index([authorId])
  @@index([createdAt])
}

// ─── Notifications ───────────────────────────────────────

enum NotificationType {
  NEW_MESSAGE
  INVESTOR_REQUEST
  APPLICATION_UPDATE
  EPISODE_STARTING
  WHEEL_RESULT
}

model Notification {
  id          String           @id @default(uuid())
  userId      String           // Target user
  type        NotificationType
  title       String
  body        String
  isRead      Boolean          @default(false)
  relatedId   String?          // ID of related resource (e.g., ChatRoom ID, Application ID)
  relatedUrl  String?          // Deep-link URL in the app
  createdAt   DateTime         @default(now())

  @@index([userId])
  @@index([userId, isRead])
}
```

---

## 7. API Specification

### 7.1 REST API Endpoints

#### Auth

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register new user | No |
| POST | `/api/auth/login` | Login | No |
| POST | `/api/auth/logout` | Logout | Yes |
| GET | `/api/auth/me` | Get current user | Yes |

#### Episodes

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/episodes` | List all episodes | No |
| GET | `/api/episodes/:id` | Get episode details | No |
| GET | `/api/episodes/:id/startups` | Get startups for episode | No |
| PUT | `/api/admin/episodes/:id` | Update episode roster | Admin |
| POST | `/api/admin/episodes/:id/start` | Start live event | Admin |
| POST | `/api/admin/episodes/:id/end` | End live event | Admin |

#### Startups

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/startups` | List all startups (with filters) | No |
| GET | `/api/startups/:id` | Get startup profile | No |
| POST | `/api/startups` | Create startup (for founders) | Founder+ |
| PUT | `/api/startups/:id` | Update startup | Founder of startup |
| DELETE | `/api/startups/:id` | Delete startup | Admin or Founder |
| GET | `/api/startups/search` | Search startups | No |

#### Voting (Live)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/vote/submit` | Submit audience vote | No (voter record created) |
| POST | `/api/vote/jury` | Submit jury scores | Jury+ |
| GET | `/api/vote/live/:episodeId` | Get live vote aggregates | No |

#### Timer (Admin Control)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/admin/timer/start` | Start pitch timer | Admin |
| POST | `/api/admin/timer/pause` | Pause timer | Admin |
| POST | `/api/admin/timer/resume` | Resume timer | Admin |
| POST | `/api/admin/timer/qa-start` | Start Q&A timer | Admin |
| GET | `/api/admin/timer/status` | Get current timer status | Admin |

#### Wheel

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/admin/wheel/spin` | Trigger wheel spin | Admin |
| GET | `/api/admin/wheel/result` | Get wheel result | Admin |

#### Networking Board

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/networking` | Get all posts | No |
| POST | `/api/networking` | Create post | No (voter record) |
| DELETE | `/api/networking/:id` | Delete post | Author or Admin |

#### Applications

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/apply` | Submit application | No |
| GET | `/api/admin/applications` | List all applications | Admin |
| PUT | `/api/admin/applications/:id/approve` | Approve application | Admin |
| PUT | `/api/admin/applications/:id/reject` | Reject application | Admin |

#### Video

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/videos/:id` | Get video details | No |
| POST | `/api/videos/upload` | Upload video | Founder+ or Admin |
| GET | `/api/videos/episode/:episodeId` | Get all videos for episode | No |

#### Diplomas & Vouchers

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/admin/diploma/generate` | Generate diploma PDF | Admin |
| POST | `/api/admin/voucher/generate` | Generate voucher | Admin |
| GET | `/api/diplomas/:id` | Download diploma | No (public link) |
| GET | `/api/vouchers/:id` | View voucher | No (public link) |

#### Leaderboard

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/leaderboard` | Get historical leaderboard | No |

#### Chat

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/chat/rooms` | List all chat rooms (global + episode rooms) | Yes |
| GET | `/api/chat/rooms/:id/messages` | Get message history (paginated) | Yes |
| POST | `/api/chat/rooms/:id/messages` | Send a new message | Yes |
| DELETE | `/api/chat/messages/:id` | Delete own message (or Admin) | Yes |
| GET | `/api/chat/rooms/episode/:episodeId` | Get episode-specific chat room | Yes |

#### Notifications

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/notifications` | Get unread notifications for current user | Yes |
| PUT | `/api/notifications/:id/read` | Mark notification as read | Yes |
| PUT | `/api/notifications/read-all` | Mark all as read | Yes |

---

### 7.2 Supabase Realtime Channels

> **Implementation note for Lovable:** All real-time functionality is handled via Supabase Realtime channels (Postgres Changes + Broadcast). No separate WebSocket server is needed.

```typescript
// Supabase Realtime channel subscriptions

// ── Event Mode Channels ──────────────────────────────────────────

// Admin broadcasts event state changes
supabase.channel('event:stage')
  .on('broadcast', { event: 'timer:update' }, ({ payload }) => {
    // payload: { elapsed: number; color: 'green'|'yellow'|'red'; remaining: number }
  })
  .on('broadcast', { event: 'timer:start' }, ({ payload }) => {
    // payload: { duration: number; type: 'PITCH' | 'QA' }
  })
  .on('broadcast', { event: 'timer:end' }, () => {})
  .on('broadcast', { event: 'slide:change' }, ({ payload }) => {
    // payload: { startupId: string; slideUrl: string; hasPresentation: boolean }
  })
  .on('broadcast', { event: 'status:change' }, ({ payload }) => {
    // payload: { status: EpisodeStatus }
  })
  .on('broadcast', { event: 'wheel:spin' }, ({ payload }) => {
    // payload: { segments: string[]; winnerIndex: number }
  })
  .on('broadcast', { event: 'wheel:result' }, ({ payload }) => {
    // payload: { winnerName: string; winnerEmail: string }
  })
  .on('broadcast', { event: 'winner:announce' }, ({ payload }) => {
    // payload: { startupName: string; scores: ScoreSummary }
  });

// Live vote aggregates (DB changes → all clients)
supabase.channel('votes:live')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'Vote',
    filter: `episodeId=eq.${episodeId}`
  }, handleNewVote);

// ── Chat Channels ─────────────────────────────────────────────────

// Subscribe to messages in a specific chat room
supabase.channel(`chat:room:${roomId}`)
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'ChatMessage',
    filter: `roomId=eq.${roomId}`
  }, (payload) => {
    // payload.new: ChatMessage — append to message list
    // Also trigger notification if user is not currently viewing room
  })
  .on('postgres_changes', {
    event: 'DELETE',
    schema: 'public',
    table: 'ChatMessage',
    filter: `roomId=eq.${roomId}`
  }, handleMessageDeleted);

// ── Notification Channel ──────────────────────────────────────────

// Per-user notification stream
supabase.channel(`notifications:user:${userId}`)
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'Notification',
    filter: `userId=eq.${userId}`
  }, (payload) => {
    // payload.new: Notification — show bell badge + toast
  });

// ── Admin Broadcast (Client → Server via Supabase Realtime) ──────

// Admin sends commands via broadcast
const adminChannel = supabase.channel('event:admin');
await adminChannel.send({
  type: 'broadcast',
  event: 'admin:load-startup',
  payload: { startupId: string }
});
await adminChannel.send({
  type: 'broadcast',
  event: 'admin:start-timer',
  payload: { type: 'PITCH' | 'QA' }
});
await adminChannel.send({
  type: 'broadcast',
  event: 'admin:spin-wheel',
  payload: {}
});
```

---

## 8. UI/UX Specifications

### 8.1 Stage View (Main Screen) — Fullscreen Kiosk Mode

**Design Principles:**
- Maximum contrast, large typography
- Color-coded timer is the primary visual element
- Minimal text, maximum impact
- Works at 4K resolution on large LED screens

**Timer Visual States:**

```
GREEN ZONE (0-40s):
┌──────────────────────────────┐
│                              │
│          STARTUP NAME         │
│                              │
│        ████████████          │
│        ██  0:35  ██          │
│        ██  0:35  ██          │
│        ████████████          │
│                              │
└──────────────────────────────┘
Background: #22c55e (green-500)
Text: White

YELLOW ZONE (40-55s):
Background: #eab308 (yellow-500)
Pulse animation on timer border

RED ZONE (55-60s):
Background: #ef4444 (red-500)
Pulse animation intensifies
```

**Branded Fallback Screen:**

```
┌──────────────────────────────┐
│   Pitch2Pitch Сезон 6, Еп. 3 │
│                              │
│                              │
│         ACME CORP             │
│                              │
│                              │
│        ████████████          │
│        ██  1:00  ██          │
│        ████████████          │
│                              │
└──────────────────────────────┘
```

### 8.2 Attendee Mobile View (QR Access)

**Design Principles:**
- Zero friction — no login required
- Single-tap voting
- Instant feedback
- Mobile-first, thumb-friendly

**Voting Interface:**

```
┌─────────────────────┐
│  Гласувай за:       │
│  ACME Corp          │
│                     │
│  Оценка:            │
│  ⭐ ⭐ ⭐ ⭐ ⭐    │
│  (1-10 скала)       │
│                     │
│  [Гласувай]         │
│                     │
│  ✅ Гласът е       │
│     записан!        │
└─────────────────────┘
```

**Wheel Entry:**

```
┌─────────────────────┐
│  Включи се в        │
│  томболата!          │
│                     │
│  Име: [_______]     │
│  Имейл: [___@__]    │
│                     │
│  [Включи се]        │
└─────────────────────┘
```

### 8.3 Admin Panel

**Design Principles:**
- One-click actions for live event control
- Clear status indicators
- Large touch targets (used on tablet/laptop)
- Real-time data visualization

---

## 9. Technology Stack

### 9.1 Recommended Stack for MVP / Hackathon

> **Note for Lovable:** This stack is optimized for Lovable's code generation. Supabase is the primary backend — it replaces Neon DB, NextAuth, Pusher, and Cloudinary for videos in a single managed service.

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | Next.js 14 (App Router) + TypeScript | SSR for SEO, API routes built-in, fast development |
| **Styling** | Tailwind CSS + shadcn/ui | Rapid UI development, accessible components |
| **Backend / Database** | Supabase (PostgreSQL) | Managed Postgres with row-level security, free tier for hackathon |
| **Auth** | Supabase Auth | Built-in OAuth (Google, GitHub), magic links, JWT sessions — no extra library needed |
| **Real-time** | Supabase Realtime | Built-in WebSocket channels for live voting, chat, and event state sync |
| **Storage** | Supabase Storage | Slides (PDF), profile images, diplomas — no video files (use YouTube links) |
| **ORM** | Prisma + Supabase client | Prisma for migrations & type-safe queries; `@supabase/supabase-js` for realtime subscriptions |
| **Video Streaming** | YouTube Live API | Stream events live directly to a YouTube Live channel; store only the YouTube video ID/URL in DB — no file hosting needed |
| **Email** | Resend | Transactional emails for Investor Match, diplomas, application status |
| **PDF Generation** | @react-pdf/renderer | Generate diplomas and vouchers as PDFs |
| **Search** | PostgreSQL full-text (MVP) → Supabase pgvector (scale) | Startup search by industry, stage, keywords |
| **Hosting** | Vercel | Zero-config deployment, edge functions, free tier |
| **Analytics** | Vercel Analytics / Plausible | Track usage without privacy concerns |

### 9.2 Alternative Stack Considerations

| Layer | Alternative | When to Use |
|-------|------------|-------------|
| Backend | Express.js + Node.js | If more control needed than Next.js API routes |
| Real-time | Pusher / Ably | If Supabase Realtime quota is exceeded at scale |
| Video | Mux + Livepeer | Production-grade custom streaming (post-MVP) |
| Wheel Animation | Konva.js / Fabric.js | Complex canvas-based wheel |
| Charts | Recharts / Nivo | Live voting bar charts |
| Email | SendGrid | Alternative to Resend for higher volume |

---

## 10. Deployment & Infrastructure

### 10.1 MVP Architecture (Hackathon / Lovable)

> **Lovable note:** Supabase is the single backend. It replaces Neon DB, NextAuth, Pusher, and Cloudinary for videos in one service. YouTube Live handles all video streaming — no media processing pipeline needed.

```mermaid
graph LR
    A[Next.js App<br/>Vercel / Lovable] --> B[Supabase<br/>PostgreSQL + Auth]
    A --> C[Supabase Realtime<br/>Chat + Live Events]
    A --> D[Supabase Storage<br/>Slides + PDFs]
    A --> E[YouTube Live API<br/>Video Links Only]
    A --> F[Resend<br/>Email]
    B --> C
    B --> D
```

### 10.2 Production Architecture

```mermaid
graph TB
    subgraph "Edge Network"
        A[CloudFlare CDN]
        B[Vercel Edge Functions]
    end

    subgraph "Application"
        C[Next.js App<br/>Vercel Pro]
    end

    subgraph "Supabase"
        E[PostgreSQL<br/>Database]
        F[Supabase Realtime<br/>Chat + Event Channels]
        G[Supabase Storage<br/>Slides + PDFs + Diplomas]
        H[Supabase Auth<br/>OAuth + Magic Links]
    end

    subgraph "External Services"
        I[YouTube Live<br/>Video Streaming + VOD]
        J[Resend<br/>Email]
    end

    A --> B --> C
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
    C --> J
```

### 10.3 Environment Variables

```env
# Supabase (replaces Neon DB + NextAuth + Pusher + Cloudinary for video)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...    # Server-side only, never expose to client
SUPABASE_JWT_SECRET=...             # For custom JWT validation

# Supabase OAuth Providers (configured in Supabase dashboard)
# GOOGLE_CLIENT_ID / GITHUB_CLIENT_ID set in Supabase Auth settings

# YouTube Data API v3 (for fetching video metadata, thumbnails)
YOUTUBE_API_KEY=AIza...

# Email
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=noreply@pitch2pitch.book

# App
NEXT_PUBLIC_APP_URL=https://pitch2pitch.book
NEXT_PUBLIC_APP_NAME=Pitch2Pitch Book
```

---

## 11. Implementation Phases

### Phase 0: Foundation (Hackathon Day 1 — Morning)

| Task | Duration | Owner |
|------|----------|-------|
| Project setup (Next.js, Tailwind, Prisma) in Lovable | 2h | Dev team |
| Supabase project creation + schema migrations | 1h | Dev team |
| Supabase Auth setup (Google OAuth + magic links) | 1h | Dev team |
| Basic layout + navigation + ChatRoom DB seed | 2h | Dev team |

**Deliverables:** Working Next.js app with Supabase auth, database connected, basic pages, global chat room seeded.

---

### Phase 1: Core Event Mode (Hackathon Day 1 — Afternoon)

| Task | Duration | Owner |
|------|----------|-------|
| Stage View component (timer + slides) | 3h | Frontend |
| Timer logic with color zones + audio cues | 2h | Frontend |
| Admin panel — basic controls | 2h | Fullstack |
| Supabase Realtime channels for event state sync | 2h | Fullstack |
| Audience voting (no login) | 3h | Fullstack |
| Live bar chart display (Supabase Realtime → vote count) | 2h | Frontend |

**Deliverables:** Functional Event Mode — timer, slides, voting, live results on main screen.

---

### Phase 2: The Book — Startup Directory (Hackathon Day 2 — Morning)

| Task | Duration | Owner |
|------|----------|-------|
| Startup profile page | 3h | Frontend |
| Startup listing + search | 2h | Fullstack |
| Episode archive page | 2h | Frontend |
| Historical leaderboard | 1h | Frontend |
| Application form | 2h | Fullstack |

**Deliverables:** Persistent directory — profiles, episodes, leaderboard, applications.

---

### Phase 3: Community Features (Hackathon Day 2 — Afternoon)

| Task | Duration | Owner |
|------|----------|-------|
| Networking Board | 2h | Fullstack |
| Investor Match ("Искам среща") | 2h | Fullstack |
| LinkedIn Auto-Connect page | 1h | Frontend |
| FAQ section | 1h | Frontend |
| Icebreaker + Countdown widgets | 1h | Frontend |

**Deliverables:** Community features — networking, investor matching, social tools.

---

### Phase 4: Finale Features (Hackathon Day 3)

| Task | Duration | Owner |
|------|----------|-------|
| Wheel of Fortune (frontend canvas) | 3h | Frontend |
| Wheel winner selection (backend) | 1h | Backend |
| Diploma PDF generation | 2h | Backend |
| Voucher generator | 2h | Backend |
| Email notifications (Resend) | 2h | Backend |
| **YouTube Live integration** — admin enters YouTube Live URL + Video ID; stored in DB; embedded on episode/startup pages | 2h | Fullstack |
| Video archive page (YouTube embeds, no file uploads) | 1h | Frontend |

**Deliverables:** Complete event experience — wheel, diplomas, vouchers, YouTube video archive.

---

### Phase 5: Polish & Demo Prep (Hackathon Day 3 — Evening)

| Task | Duration | Owner |
|------|----------|-------|
| UI polish + responsive fixes | 2h | Frontend |
| End-to-end demo flow | 2h | Dev team |
| Bug fixes | 2h | Dev team |
| Documentation | 1h | Dev team |

**Deliverables:** Production-ready demo, documentation, deployment.

---

## 12. Security & Privacy

### 12.1 Data Protection

| Concern | Mitigation |
|---------|-----------|
| **Voter privacy** | Voter names/emails stored only for wheel eligibility. No public display of voter data. |
| **Founder contact info** | Contact details visible only to registered users (investors/mentors). Anonymous browsing sees "Register to contact" CTA. |
| **Admin access** | 2FA required for admin panel. Supabase Row Level Security (RLS) enforced on all tables. |
| **Video content** | Only YouTube URLs stored — no raw video data in the platform. No signed URL complexity. |
| **Chat content** | Chat messages visible only to registered (authenticated) users. Supabase RLS policies enforce this. Anonymous visitors cannot access chat. |
| **GDPR compliance** | Data retention policy: voter data deleted 30 days after event unless opted in. Export/delete account option. |

### 12.2 Rate Limiting

```typescript
// API rate limits
const rateLimits = {
  vote: { max: 1, window: '5m', per: 'voterId' },      // One vote per voter per startup
  networking: { max: 5, window: '1h', per: 'authorEmail' },
  apply: { max: 1, window: '30d', per: 'founderEmail' },
  wheelEntry: { max: 1, window: 'event', per: 'voterEmail' },
  admin: { max: 10, window: '1m', per: 'ip' },          // Admin actions
};
```

### 12.3 Input Validation

- All form inputs validated on both client and server.
- File uploads: PDF only for slides (max 10MB, via Supabase Storage). Video URLs accepted only from `youtube.com` and `youtu.be` domains.
- XSS protection: All user-generated content (chat messages, networking posts) rendered with HTML sanitization (`DOMPurify`).
- CSRF protection: Supabase Auth handles CSRF tokens automatically via JWT.
- Chat rate limiting: max 10 messages per minute per user (enforced server-side via Supabase Edge Function or middleware).

---

## 13. Appendices

### Appendix A: Glossary (Bulgarian → English)

| Bulgarian | English |
|-----------|---------|
| Пич | Pitch |
| Идея | Idea |
| Изпълнение | Execution |
| Пич (оценка) | Pitch (rating) |
| Публика | Audience |
| Жюри | Jury |
| Сезон | Season |
| Епизод | Episode |
| Търся | I'm looking for |
| Предлагам | I'm offering |
| Искам среща | I want a meeting |
| Победител | Winner |
| Колело на късмета | Wheel of Fortune |
| Нетуъркинг | Networking |

### Appendix B: Event Flow (Complete Timeline)

```
T-30 min  │ Icebreaker Question + Countdown on main screen
          │ Networking Board opens for attendees
          │ QR code displayed: "Гласувай / Включи се в томболата"

T-0 min   │ Episode starts — Admin loads Startup 1
T+0:01    │ Pitch timer starts (1 min) — slide shown or branded screen
T+0:50    │ Audio cue #1 (discreet "дзън")
T+1:00    │ Audio cue #2 (definitive end) — timer stops

T+1:01    │ Admin starts Q&A timer (5 min)
T+1:01    │ Live audience voting bar chart appears on main screen
          │ Jury scores submitted via mobile panel

T+6:00    │ Q&A timer ends — final scores displayed
T+6:30    │ Next startup loads → repeat from T+0:01

...       │ (Repeat for all 4-6 startups)

T+~45 min │ All pitches complete — Admin announces winner
          │ Confetti animation on main screen
          │ Physical voucher presented on stage

T+~50 min │ Wheel of Fortune spin (audience prize)
          │ Networking Board visible on attendee phones
          │ LinkedIn Auto-Connect page opens

T+~60 min │ Event ends — platform transitions to "The Book" mode
```

### Appendix C: MVP Scope — Must Have vs Nice to Have

| Feature | MVP | Post-MVP |
|---------|-----|----------|
| Visual Timer | ✅ | — |
| Audio Cues | ✅ | — |
| Slide Display | ✅ | — |
| Audience Voting (Live) | ✅ | — |
| Jury Scoring Panel | ✅ | — |
| Live Bar Chart | ✅ | — |
| Admin Control Panel | ✅ | — |
| Startup Profiles | ✅ | — |
| Episode Archive | ✅ | — |
| Historical Leaderboard | ✅ | — |
| Application Form | ✅ | — |
| Networking Board | ✅ | — |
| Wheel of Fortune | ✅ | — |
| Diploma Generation | ✅ | — |
| Investor Match Email | ✅ | — |
| **Live Chat (Global + Episode rooms)** | ✅ | — |
| **In-app Notifications (bell + count)** | ✅ | — |
| **Chat Emoji Picker** | ✅ | — |
| **YouTube Live Video Integration** | ✅ YouTube links | ✅ Custom player |
| Video Archive | ✅ YouTube embeds | — (no file hosting needed) |
| LinkedIn Auto-Connect | ✅ Basic | ✅ QR + Deep links |
| Digital Voucher | ✅ Basic | ✅ Branded PDF + Viber |
| FAQ Section | ✅ Static | ✅ Chatbot |
| Icebreaker / Countdown | ✅ | — |
| Pitch Dictionary | ✅ | — |
| Search & Filters | ⚠️ Basic | ✅ Supabase pgvector |
| Direct Messages (1-on-1 chat) | ❌ | ✅ Post-MVP |
| Mentor Matching | ❌ | ✅ AI-powered |
| Multi-language (EN/BG) | ❌ | ✅ i18n |
| Mobile App | ❌ | ✅ React Native |

### Appendix D: Key Design Decisions

1. **Public-first content:** Anyone can browse the Book without registering. This maximizes reach and lowers friction for discovery.

2. **QR-based attendee access:** No app download, no complex registration. Scan → vote → enter wheel. Three taps maximum.

3. **Admin-controlled event flow:** The organizer has full control via a single dashboard. Every state transition is explicit (no auto-advancing).

4. **Supabase Realtime for everything real-time:** Replaces Pusher/Ably and a custom WebSocket server. One service handles live voting, event state sync, and chat. Lovable integrates natively with Supabase.

5. **YouTube Live for video streaming:** No RTMP infrastructure, no video processing pipeline, no storage costs. Organizer starts a YouTube Live stream, pastes the URL into the admin panel — the platform embeds it. After the event, the recording URL is saved automatically. All historical videos live on YouTube; the platform stores only the IDs.

6. **Live Chat with Supabase Realtime:** Chat rooms (global + per-episode) are backed by Postgres rows. Supabase Realtime broadcasts INSERT events to all subscribed clients instantly. Emoji are stored as standard Unicode characters — no special encoding needed.

7. **In-app notifications via Postgres:** A `Notification` table row triggers a Supabase Realtime event to the specific user's channel. The bell icon shows an unread count badge. No push notification service needed for MVP.

8. **Canvas-based wheel:** More visually impressive than CSS-only. Uses `canvas-confetti` for the winner announcement effect.

9. **Prisma ORM + Supabase client:** Prisma handles migrations and type-safe queries. `@supabase/supabase-js` handles realtime subscriptions and auth token management — they coexist cleanly.

10. **Next.js App Router:** SSR for SEO (important for the Book's discoverability), API routes for backend logic, edge functions for performance.

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-04 | AI Assistant | Initial architecture & specification document |
| 2.0 | 2026-06-07 | AI Assistant | Added Live Chat module (Supabase Realtime, emoji, notifications); switched video to YouTube Live (links only, no file hosting); migrated entire backend to Supabase (replaces Neon DB, NextAuth, Pusher, Cloudinary for video); marked as Lovable-ready |

---

*End of Document*
