# Graph Report - MeuCaminho  (2026-12-03)

## Corpus Check
- Corpus is ~41,653 words - fits in a single context window. You may not need a graph.

## Summary
- 461 nodes · 827 edges · 34 communities (26 shown, 8 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 9 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 33

## God Nodes (most connected - your core abstractions)
1. `useAuth()` - 37 edges
2. `App()` - 27 edges
3. `react` - 26 edges
4. `Bible()` - 20 edges
5. `mongoose` - 17 edges
6. `express` - 16 edges
7. `api` - 16 edges
8. `auth()` - 15 edges
9. `react-router-dom` - 15 edges
10. `Home()` - 12 edges

## Surprising Connections (you probably didn't know these)
- `App()` --calls--> `Bible()`  [EXTRACTED]
  frontend/src/App.jsx → frontend/src/pages/Bible.jsx
- `App()` --calls--> `Curiosities()`  [EXTRACTED]
  frontend/src/App.jsx → frontend/src/pages/Curiosities.jsx
- `App()` --calls--> `Home()`  [EXTRACTED]
  frontend/src/App.jsx → frontend/src/pages/Home.jsx
- `DailyMissionBoard()` --calls--> `useAuth()`  [EXTRACTED]
  frontend/src/components/Home/DailyMissionBoard.jsx → frontend/src/context/AuthContext.jsx
- `Bible()` --calls--> `useAuth()`  [EXTRACTED]
  frontend/src/pages/Bible.jsx → frontend/src/context/AuthContext.jsx

## Import Cycles
- None detected.

## Communities (34 total, 8 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.07
Nodes (47): App(), PrivateRoute(), PublicRoute(), SocialShare(), PaywallModal(), BottomNav(), navItems, Header() (+39 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (34): mongoose, subscriptionSchema, dependencies, bcryptjs, cors, dotenv, express, jsonwebtoken (+26 more)

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (30): dependencies, axios, react, react-dom, react-router-dom, description, devDependencies, autoprefixer (+22 more)

### Community 3 - "Community 3"
Cohesion: 0.11
Nodes (25): Bible(), checkPartialDownload(), handleSearchChange(), handleSearchFilterChange(), loadChapter(), performSearch(), removeFullTranslationOffline(), saveFullTranslationOffline() (+17 more)

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (17): mongoose, User, app, conectarDB, cors, express, frontendDistPath, http (+9 more)

### Community 5 - "Community 5"
Cohesion: 0.10
Nodes (20): dependencies, @capacitor/android, @capacitor/cli, @capacitor/core, devDependencies, @capacitor/assets, concurrently, name (+12 more)

### Community 6 - "Community 6"
Cohesion: 0.12
Nodes (16): authRateLimiter(), checkDailyLimit(), rateLimitMap, User, { auth }, { checkDailyLimit, authRateLimiter }, express, Lesson (+8 more)

### Community 7 - "Community 7"
Cohesion: 0.11
Nodes (16): Curiosity, curiosityData, Devotional, devotionalData, Lesson, lessonData, Mission, missionData (+8 more)

### Community 8 - "Community 8"
Cohesion: 0.25
Nodes (10): additionalContent, practiceContent, studyContent, archaeologyContent, curiosityContent, lexiconContent, teologiaContent, videosContent (+2 more)

### Community 9 - "Community 9"
Cohesion: 0.33
Nodes (15): AUTH_STORAGE_KEYS, AuthContext, AuthProvider(), clearSession(), clearSessionData(), getOrCreateDeviceId(), getStorageBackends(), getStorageValue() (+7 more)

### Community 10 - "Community 10"
Cohesion: 0.26
Nodes (8): DailyLessonCard(), DailyMissionBoard(), DailyReminder(), StreakCounter(), XPProgress(), MissionSelectionModal(), Home(), QuickAction()

### Community 11 - "Community 11"
Cohesion: 0.14
Nodes (11): bibleReadingSchema, mongoose, mongoose, progressSchema, { auth }, BibleReading, categoryBooks, chapterTotals (+3 more)

### Community 12 - "Community 12"
Cohesion: 0.18
Nodes (8): jwt, User, { auth }, express, jwt, router, User, jsonwebtoken

### Community 13 - "Community 13"
Cohesion: 0.18
Nodes (10): auth(), { auth }, express, router, User, { auth }, Curiosity, express (+2 more)

### Community 14 - "Community 14"
Cohesion: 0.20
Nodes (9): { auth }, { authRateLimiter }, createFromPublicVerse(), Devotional, devotionalPool, express, getPortugueseDevotionalForDate(), router (+1 more)

### Community 15 - "Community 15"
Cohesion: 0.22
Nodes (4): bcrypt, mongoose, userSchema, User

### Community 16 - "Community 16"
Cohesion: 0.22
Nodes (8): { auth }, express, Feedback, nodemailer, router, transporter, User, nodemailer

### Community 17 - "Community 17"
Cohesion: 0.25
Nodes (7): { auth }, BibleReading, books, express, fallbackTranslations, router, User

### Community 18 - "Community 18"
Cohesion: 0.29
Nodes (5): achievementSchema, mongoose, feedbackSchema, mongoose, mongoose

### Community 19 - "Community 19"
Cohesion: 0.29
Nodes (5): devotionalSchema, mongoose, Devotional, mongoose, ptBrContent

### Community 20 - "Community 20"
Cohesion: 0.43
Nodes (5): categories, Curiosities(), getCategoryColor(), getCategoryIcon(), getMockCuriosities()

### Community 21 - "Community 21"
Cohesion: 0.33
Nodes (5): Achievement, { auth }, express, router, User

### Community 22 - "Community 22"
Cohesion: 0.33
Nodes (5): { auth }, express, Mission, router, User

### Community 23 - "Community 23"
Cohesion: 0.33
Nodes (5): { auth }, express, Plan, Progress, router

### Community 24 - "Community 24"
Cohesion: 0.33
Nodes (5): { auth }, express, router, TheologyUnit, User

### Community 25 - "Community 25"
Cohesion: 0.33
Nodes (3): assert, test, User

## Knowledge Gaps
- **11 isolated node(s):** `dotenv`, `nodemon`, `tailwindcss`, `postcss`, `autoprefixer` (+6 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 255 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **8 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `express` connect `Community 13` to `Community 1`, `Community 4`, `Community 6`, `Community 11`, `Community 12`, `Community 14`, `Community 16`, `Community 17`, `Community 21`, `Community 22`, `Community 23`, `Community 24`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Bible()` (e.g. with `loadPublicBooks()` and `loadPublicTranslations()`) actually correct?**
  _`Bible()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `dotenv`, `nodemon`, `tailwindcss` to the rest of the system?**
  _11 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.07059607059607059 - nodes in this community are weakly interconnected._
- **Why does `mongoose` connect `Community 18` to `Community 1`, `Community 4`, `Community 7`, `Community 11`, `Community 15`, `Community 19`, `Community 26`, `Community 27`, `Community 28`, `Community 29`, `Community 30`, `Community 31`?**
  _High betweenness centrality (0.051) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.05405405405405406 - nodes in this community are weakly interconnected._
- **Why does `react` connect `Community 0` to `Community 2`, `Community 3`, `Community 8`, `Community 9`, `Community 10`, `Community 20`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._