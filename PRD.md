# PRD: TikTok Clone (working title "Alpha")

**Status:** Draft · **Owner:** tejasvi.tyagi · **Last updated:** 2026-06-22

---

## 1. Overview

A mobile short-form vertical video app where users scroll an endless, personalized
feed of videos, post their own, and engage through likes, comments, and follows.

**One-liner:** _A TikTok-style vertical video app for iOS/Android, built to
demonstrate end-to-end full-stack and video-handling skills._

## 2. Problem & Goals

This is a **learning / portfolio** project. The goal is not to out-compete
TikTok but to build a credible, polished slice of its core experience that
exercises the hard parts of the problem: video upload/playback at scale, an
infinite feed, social engagement loops, and a working recommendation engine.

**Goals**
- Ship a working vertical-video feed with smooth playback on real devices.
- Implement the full create → post → consume → engage loop end to end.
- Implement a recommendation feed that demonstrably improves with engagement.
- Produce a codebase clean enough to showcase in a portfolio / interview.

**Non-goals (V1)**
- In-app video recording, editing, filters, or effects.
- Monetization, ads, creator payouts.
- Direct messages, live streaming, duets/stitches.
- Content moderation at scale (basic report-only is enough).

## 3. Tech Stack

Decided:
- **Frontend:** React Native (single codebase, iOS + Android). _Assumed from
  "React framework" + mobile target — change if web React was intended._
- **Runtime / backend logic:** Node.js (Cloud Functions for Firebase for
  server-side logic: feed assembly, counters, fan-out).
- **Data / infra:** Firebase
  - **Firestore** — users, videos, follows, likes, comments, engagement events.
  - **Cloud Storage** — raw video + thumbnails.
  - **Firebase Auth** — sign-up / login.
  - **Cloud Functions (Node)** — recommendation scoring, denormalized counters.

## 4. Target Users & Personas

The app skews **young (Gen Z, ~13–24)**, mobile-native, short attention span,
and socially driven. Design and copy should feel native to that audience: fast,
playful, low-friction, video-first.

| Persona | Who | Primary need | Volume |
|---|---|---|---|
| **The Scroller (Maya, 17)** | Watches far more than she posts. Opens the app to kill 5 minutes, stays 40. | An endless feed that "gets her" instantly, with zero setup. | ~80% of users — design for her first |
| **The Casual Creator (Leo, 20)** | Posts occasionally for friends; reacts to trends. | Frictionless posting; quick validation (likes/comments). | ~15% |
| **The Aspiring Creator (Zoe, 22)** | Wants reach and a following; studies what performs. | A fair feed that can surface a new creator; visible growth (followers, views). | ~5%, but drives content supply |
| **The Engager (Sam, 16)** | Comments, shares, follows heavily. | Easy, fast interaction without leaving the video. | overlaps Scroller |

**Key insight:** The Scroller funds the whole system with attention; the
Aspiring Creator supplies content. A good recommendation algorithm must serve
both — instant relevance for viewers AND a fair shot at distribution for new
creators (see §8).

## 5. Design Principles (simple, easy, young-first)

1. **Video is the UI.** Full-screen, edge-to-edge, autoplay-on-focus. Chrome is
   minimal and overlaid, never a separate screen.
2. **Thumb-first, gesture-driven.** Swipe up/down to navigate, double-tap to
   like, tap to pause. No menus where a gesture works.
3. **Zero onboarding friction.** A new user lands in a watchable feed within
   seconds; one lightweight interest picker, skippable.
4. **Instant feedback.** Likes, follows, comments respond optimistically (UI
   updates immediately, syncs in background).
5. **Bold, playful, high-contrast.** Big tap targets, expressive motion, dark
   default (video looks best on black). Aimed at a young, mobile-native eye.
6. **Lurker-friendly.** You can get full value without ever posting or even
   making an account (browse first, sign up to engage).

## 6. Success Metrics

- **Playback quality:** video starts < 1s on Wi-Fi; no buffering on swipe (next
  1–2 videos preloaded).
- **Engagement loop works:** viewer can watch → like → comment → follow without
  leaving the feed.
- **Create loop works:** creator uploads a video and sees it in profile + feed.
- **Recommendation works:** average watch-completion rate and session length
  trend up as the feed learns a user's taste (measurable in analytics).

## 7. Scope — V1 (MVP)

**MVP definition:** the thinnest build that proves the core loop end to end —
_a young user can open the app, immediately watch a relevant, personalized feed,
engage with it, and post their own video._ Everything not required for that
sentence is deferred (§9).

### 7.1 Auth & Profile
- Sign up / log in via Firebase Auth (email or OAuth).
- Browse without an account; prompt to sign up only when engaging.
- Profile: avatar, username, bio, grid of own posts, follower/following counts.

_Story:_ As a new user, I can start watching immediately and only sign up when I
want to like, comment, or post.

### 7.2 Video Upload
- Pick a video from the device library (no in-app recording in V1).
- Add a caption + optional hashtags.
- Upload shows progress; thumbnail auto-generated; success/failure states.

_Story:_ As a creator, I can upload a video with a caption so it appears in the
feed and on my profile.
_Acceptance:_ common formats handled; failures recoverable; post appears in my
profile immediately.

### 7.3 The Feed (personalized)
- Full-screen vertical player, one video per screen, autoplay on focus.
- Swipe up/down to navigate; next 1–2 videos preloaded.
- Two tabs: **For You** (recommended, §8) and **Following** (chronological from
  followed creators).
- Every watch logs an engagement event (watch time, completion, skip) feeding §8.

_Story:_ As a viewer, I swipe through full-screen autoplaying videos tuned to my
taste so I can browse continuously.
_Acceptance:_ swipe-to-next < 100ms perceived; only focused video plays audio;
"For You" visibly adapts to what I watch/like.

### 7.4 Engagement
- Like / unlike (with count), double-tap shortcut.
- Comment + view thread.
- Follow / unfollow from the video or profile.
- Share (copy link / native share sheet).

_Story:_ As a viewer, I can like, comment, follow, and share without leaving the
feed.

### 7.5 Basic Discovery
- Tap into any creator's profile from a video.
- Simple username search.
- (Stretch) hashtag tap → videos with that tag.

## 8. Recommendation Algorithm ("For You")

The goal: maximize relevant watch time for viewers while giving new content a
fair chance to be discovered. We take a **phased** approach — ship a transparent
heuristic first, evolve toward learned ranking.

### 8.1 Signals (logged per watch as engagement events)

Strength of signal, strongest first:
- **Completion rate** — % of the video watched (the single most predictive
  signal; a fully-watched short video is a strong positive).
- **Re-watch / loop** — watched more than once.
- **Share** — strongest *explicit* positive (intent to spread).
- **Comment** — high-intent engagement.
- **Like** — positive but cheap.
- **Follow-after-watch** — very strong creator-affinity signal.
- **Watch time (absolute seconds).**
- **Negative:** fast skip / scroll-away in < ~2s, "not interested", hide.

### 8.2 Candidate generation (build a pool, then rank)

For each feed request, assemble ~a few hundred candidates from:
1. **Followed + network** — recent videos from followed creators and their
   interactions.
2. **Content affinity** — videos sharing hashtags / sounds / creators the user
   has engaged with positively.
3. **Trending** — globally high-velocity videos (engagement per impression in a
   recent time window).
4. **Exploration** — a deliberate slice of fresh / unseen / new-creator content
   (this is what prevents filter-bubble lock-in and cold-starts new creators).

### 8.3 Ranking (V1 — heuristic score in a Node Cloud Function)

Score each candidate and sort. A simple, tunable linear model:

```
score =  w1 * predicted_completion_affinity   // similarity of video's tags/creator
       + w2 * video_engagement_rate           // global (likes+comments+shares)/views
       + w3 * freshness_decay                  // newer ranks higher (time decay)
       + w4 * creator_affinity                 // user's history with this creator
       + w5 * exploration_bonus               // boost for unseen / new content
       - w6 * already_seen_penalty             // never repeat a watched video
       - w7 * staleness_penalty
```

- Weights start hand-tuned and are adjusted by observing metrics (§6).
- **De-duplication:** never re-serve a watched video; cap consecutive videos
  from the same creator to keep variety.
- **Exploration vs. exploitation:** reserve a fixed fraction of slots (e.g.
  ~10–20%) for exploration so the feed keeps learning and new creators surface.

### 8.4 Cold start

- **New user:** lightweight interest picker on first open seeds initial tags;
  until enough signal accrues, lean on trending + diversity, then personalize.
- **New video:** push to a small test audience; if early engagement rate beats a
  threshold, widen distribution in waves ("graduation"). This gives any creator
  a fair shot regardless of follower count.

### 8.5 How it's built on this stack

- Engagement events written to Firestore (or a lightweight queue) on each watch.
- A **Node Cloud Function** aggregates per-video engagement stats and per-user
  affinity profiles (running counts of tags/creators the user engages with).
- Feed request → Cloud Function does candidate gen + scoring → returns an ordered
  list of video IDs; client streams them.
- Precompute hot aggregates (trending, video engagement rate) on a schedule to
  keep request-time work cheap.

### 8.6 Future (post-MVP)

- Replace the linear score with a learned model (logistic regression →
  gradient-boosted trees → embeddings) trained on logged engagement.
- Collaborative filtering / two-tower embeddings for user↔video similarity.
- Real-time session adaptation (the feed reacts within the same session).

## 9. Out of Scope / Future

| Feature | Why deferred |
|---|---|
| In-app recording & editing | Camera + editing is its own project |
| Filters / effects / AR | Out of learning scope for V1 |
| Direct messages | Separate real-time system |
| Live streaming | Major infra |
| Duets / stitches | Depends on recording pipeline |
| Sounds / audio library | Add after core feed is solid |
| Learned ML ranking model | V1 ships heuristic ranking first (§8.6) |
| Push notifications | Add after engagement loop works |

## 10. Constraints, Dependencies & Open Questions

**Constraints**
- Firebase free/blaze tier limits: Firestore reads and Storage egress are the
  real cost drivers — keep test data small; cache/precompute aggregates.
- Video transcoding: V1 may serve raw uploads; a transcoding step (e.g. an
  extension or external service) may be needed for consistent playback.

**Open questions**
- "React framework" = React Native (assumed) or React web? _(affects everything)_
- Auth method: email/password vs. OAuth (Google/Apple)?
- Transcoding: raw playback in V1, or transcode on upload?
- Where do engagement aggregates live — Firestore counters, or a separate
  analytics store?

---

_Next step: confirm React Native vs. web, then write the tech spec
(Firestore data model, Cloud Function APIs, feed pipeline) — separate from this
PRD. Tip: run `/grill-me` on this doc to pressure-test the open questions._
