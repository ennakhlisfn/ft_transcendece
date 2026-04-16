# CFit — Bug Tracker

---

## ✅ BUG-001 — User Always Redirected Back to Onboarding After Login

**Status:** Fixed (latest commit)
**File:** `Front-End/src/stores/authStore.js` — line 78

### Description
After completing onboarding and logging out, logging back in always redirected the user to `/onboarding` instead of `/dashboard`.

### Root Cause
`isOnboarded()` was checking for `user.onboarded` which the backend never returns.

### Fix Applied
```js
return !!(state.user.weight && state.user.height && state.user.goal);
```

### Verified
✅ Tested — Login after onboarding correctly routes to `/dashboard`

---

## ⚠️ BUG-002 — Onboarding Profile Data Not Saved (401 Unauthorized)

**Status:** Not currently reproducible / Partially mitigated
**Files:**
- `Front-End/src/components/auth/OnboardingBasicInfo.jsx` — line 37
- `Front-End/src/components/auth/OnboardingGoalsActivity.jsx` — line 45

### Description
`PATCH /v1/users/:id` can fail with `401 Unauthorized` if the `access_token` expires (15-min TTL) or the page is refreshed mid-onboarding.

### Partial Mitigation
`isAuthenticated()` now also accepts `refresh_token`. No explicit `initAuth()` guard added yet.

### Fix Needed
Add `await initAuth()` before `updateProfile()` in both onboarding steps.

---

## ✅ BUG-003 — All Paginated List Endpoints Return 500

**Status:** Fixed (latest commit)
**File:** `Backend/api/helpers.go` — line 150

### Description
Every paginated list endpoint returned `500 Internal Server Error` because `ORDER BY` was leaking into the `COUNT` query, which PostgreSQL rejects.

### Fix Applied
```go
query.Session(&gorm.Session{NewDB: false}).Model(&t).Count(&totalCount)
```

### Verified
✅ To be tested after backend rebuild

---

## 🔴 BUG-004 — RestTimer Calls setState During Render (React Violation)

**Status:** Open
**File:** `Front-End/src/components/user/Workouts/Workouts.jsx` — line 2449

### Description
When the rest timer reaches 0, it calls `onSkip()` (which updates state in `ActiveSession`) from inside a `setRestTime()` state updater callback. React forbids updating another component's state during a render cycle.

### Console Warning
```
Cannot update a component (`ActiveSession`) while rendering a different component (`RestTimer`).
```

### Root Cause
```js
// WRONG — calling external setState inside a state updater
setRestTime(t => {
  if (t <= 1) {
    onSkipRef.current?.(); // ← triggers setState on ActiveSession during render
    return 0;
  }
  return t - 1;
});
```

### Fix Needed
Move `onSkipRef.current?.()` outside the state updater into a `useEffect` that watches when `restTime` reaches 0:
```js
useEffect(() => {
  if (restTime === 0) {
    onSkipRef.current?.();
  }
}, [restTime]);
```

---

## ✅ Tested & Working

| Feature | Endpoint | Status |
|---------|----------|--------|
| Registration | `POST /v1/auth/register` | ✅ Working |
| Login | `POST /v1/auth/login` | ✅ Working |
| Duplicate email rejection | `POST /v1/auth/register` | ✅ Working |
| Logout | `POST /v1/auth/logout` | ✅ Working |
| Onboarding Basic Info | `PATCH /v1/users/:id` | ✅ Working |
| Onboarding Goals | `PATCH /v1/users/:id` | ✅ Working |
| Login after onboarding | Route guard | ✅ Working |
