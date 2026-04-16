# CFit — Endpoint Coverage Tracker

Track which frontend pages are linked to the backend and what still needs testing or implementation.

---

## Legend
- ✅ Linked & Tested
- 🔄 Linked but NOT Tested yet
- ❌ Not Linked (hardcoded/dummy data)
- 🚫 Blocked by a known bug

---

## 🔐 Authentication

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Register | `POST /v1/auth/register` | `/signup` | ✅ |
| Login | `POST /v1/auth/login` | `/login` | ✅ |
| Two-Factor Auth | `POST /v1/auth/login` (with totp_code) | `/2fa-challenge` | 🔄 |
| Logout | `POST /v1/auth/logout` | Bottom nav | ✅ |
| Refresh token | `POST /v1/auth/refresh` | Auto (client.js) | 🔄 |
| Get sessions | `GET /v1/auth/sessions` | `/settings` | 🔄 |
| Revoke session | `DELETE /v1/auth/sessions/:id` | `/settings` | 🔄 |

---

## 👤 User Profile & Onboarding

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Save basic info (Step 1) | `PATCH /v1/users/:id` | `/onboarding` | ✅ |
| Save goals (Step 2) | `PATCH /v1/users/:id` | `/onboarding` | ✅ |
| Load nutrition targets | `GET /v1/users/:id/nutrition-targets` | `/onboarding` Step 3 | 🔄 |
| Get daily summary | `GET /v1/users/:id/summary` | `/dashboard` | ❌ Hardcoded |
| Get streaks | `GET /v1/users/:id/streaks` | `/dashboard` | ❌ Hardcoded |

---

## 🏠 Dashboard

| Widget | Endpoint | Status |
|--------|----------|--------|
| Calories today | `GET /v1/users/:id/summary` | ❌ Hardcoded |
| Macro rings (Protein/Carbs/Fat) | `GET /v1/users/:id/summary` | ❌ Hardcoded |
| Weekly workout counter | `GET /v1/users/:id/streaks` | ❌ Hardcoded |
| Training streak calendar | `GET /v1/users/:id/streaks` | ❌ Hardcoded |
| Notifications badge | `GET /v1/notifications` | ❌ Hardcoded (badge always shows 3) |

---

## 🥗 Nutrition

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Get today's meals | `GET /v1/meals?date=...` | `/nutrition` | 🚫 BUG-003 |
| Create a meal | `POST /v1/meals` | `/nutrition` | 🔄 |
| Add food to meal | `POST /v1/meal-foods` | `/nutrition/food-search` | 🔄 |
| Search USDA foods | `GET /v1/foods?q=...` | `/nutrition/food-search` | 🔄 |
| Create custom recipe | `POST /v1/recipes` | `/nutrition/recipe` | 🔄 |
| Delete a meal | `DELETE /v1/meals/:id` | `/nutrition` | 🔄 |
| Nutrition history | `GET /v1/meals` | `/nutrition/history` | 🚫 BUG-003 |

---

## 💪 Workouts

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Get workout history | `GET /v1/workouts` | `/workouts` | 🚫 BUG-003 |
| Start new workout | `POST /v1/workouts` | `/workouts` | 🔄 |
| Add exercise to workout | `POST /v1/workout-exercises` | Active session | 🔄 |
| Log a set | `POST /v1/workout-sets` | Active session | 🔄 |
| Update a set | `PATCH /v1/workout-sets/:id` | Active session | 🔄 |
| Delete a set | `DELETE /v1/workout-sets/:id` | Active session | 🔄 |
| Finish workout | `PATCH /v1/workouts/:id` | Active session | 🔄 |
| Log cardio | `POST /v1/cardio` | Active session | 🔄 |
| Get workout templates | `GET /v1/workout-templates` | `/workouts` | 🚫 BUG-003 |
| Create template | `POST /v1/workout-templates` | `/workouts` | ❌ Not implemented |

---

## ⚖️ Weight Tracker

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Get weight history | `GET /v1/weight-entries` | `/weight` | 🚫 BUG-003 |
| Log new weight | `POST /v1/weight-entries` | `/weight` | 🔄 |

---

## 📈 Progress & Analytics

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Personal records | `GET /v1/users/:id/records` | `/progress` | 🔄 |
| Workout stats | `GET /v1/users/:id/workout-stats` | `/progress` | 🔄 |
| Activity calendar | `GET /v1/users/:id/activity-calendar` | `/progress` | 🔄 |
| Streaks & adherence | `GET /v1/users/:id/streaks` | `/progress` | 🔄 |
| Weekly summary | `GET /v1/users/:id/weekly-summary` | `/progress` | 🔄 |
| Exercise history/progression | `GET /v1/exercises/:id/history` | `/progress` | 🔄 |

---

## 🏆 Leaderboard

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Get rankings | `GET /v1/leaderboard` | `/leaderboard` | 🔄 |

---

## 🔔 Notifications

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Get notifications | `GET /v1/notifications` | `/notifications` | 🔄 |
| Mark as read | `PATCH /v1/notifications/:id` | `/notifications` | 🔄 |

---

## 🤖 AI Coach

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| Send message | `POST /v1/chat` | `/ai` | 🔄 |
| Get chat history | `GET /v1/chat/history` | `/ai` | 🔄 |
| Submit feedback | `POST /v1/chat/feedback` | `/ai` | 🔄 |

---

## ⚙️ Settings

| Action | Endpoint | UI Location | Status |
|--------|----------|-------------|--------|
| View active sessions | `GET /v1/auth/sessions` | `/settings` | 🔄 |
| Revoke a session | `DELETE /v1/auth/sessions/:id` | `/settings` | 🔄 |
| Export my data | `GET /v1/export` | `/settings` | 🔄 |
| Delete account | `DELETE /v1/users/:id` | `/settings` | 🔄 |

---

## ❌ Not Linked To Backend At All

| Feature | Notes |
|---------|-------|
| Dashboard stats & widgets | Still all hardcoded dummy data |
| Exercise search (Python microservice) | No `GET /v1/exercises` call in UI |
| Create workout template | `POST /v1/workout-templates` not wired to any button |
