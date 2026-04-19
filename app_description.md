Here's the full prompt for your AI code generator:

---

**App prompt:**

---

Build a mobile-first progressive web app (PWA) called **Ken** — an event budget and task management tool. The app is fully client-side with no backend; all data is persisted in `localStorage`. On load, the app must request fullscreen via the Fullscreen API and behave like a native app (no browser chrome visible, no scrolling on the root, smooth page transitions).

---

**Design language**

Minimalist and clean. White surfaces. No gradients, no drop shadows. Flat UI. System font stack. All text in sentence case. Status badges use colored pills (soft fill + matching text). Primary accent color: `#2563EB` (blue). Neutral grays for borders and secondary text. The layout is strictly vertical / single-column. Comfortable touch targets (min 44px height). Bottom navigation bar with icons (no labels needed — just icons).

---

**Core data model (localStorage)**

```json
{
  "events": [
    {
      "id": "uuid",
      "name": "string",
      "date": "ISO date string",
      "estimatedBudget": number,
      "participantCount": number,
      "expenses": [Expense],
      "tasks": [Task]
    }
  ]
}
```

**Expense object:**
```json
{
  "id": "uuid",
  "name": "string",
  "category": "string",
  "supplierPhone": "string",
  "totalAmount": number,
  "hasAdvancePayment": boolean,
  "payments": [
    {
      "id": "uuid",
      "label": "string",
      "amount": number,
      "dueDate": "ISO date string",
      "status": "pending" | "paid" | "overdue" | "cancelled"
    }
  ]
}
```

**Task object:**
```json
{
  "id": "uuid",
  "title": "string",
  "description": "string",
  "status": "open" | "in_progress" | "done",
  "dueDate": "ISO date string"
}
```

---

**Screens**

**1. Events list (home)**
- Header: "My Events"
- Each event shown as a card: event name, date, days remaining badge (e.g. "in 12 days"), progress bar showing budget used vs estimated, open tasks count badge
- FAB button (+) to create a new event
- Tap card → navigate to Event Dashboard

**2. Create / Edit event**
- Form fields: Event name, date (date picker), estimated budget (number input), participant count (number input)
- Save → return to events list

**3. Event Dashboard**
- Header: event name + date
- Summary row (4 metric cards):
  - Total estimated budget
  - Total spent (sum of all paid payments)
  - Remaining budget
  - Cost per participant (total spent ÷ participant count)
- "Days until event" countdown with large number display
- Open tasks count (tappable — navigates to Tasks screen)
- Expenses list below, each card showing: expense name, total amount, payment status summary (e.g. "2 of 3 paid")
- FAB (+) to add expense

**4. Add / Edit expense**
- Fields: name, category (free text), supplier phone (tel input with tap-to-call), total amount
- Toggle: "Has advance payment?" — if ON, show a dynamic payment schedule builder:
  - User can add multiple payment entries, each with: label (e.g. "Deposit", "Final payment"), amount, due date, status selector (pending / paid / overdue / cancelled)
  - Amounts must sum to total — show a live "remaining to allocate" counter
- If no advance payment toggle, create a single payment entry automatically (full amount, status = pending)
- Save → return to Event Dashboard

**5. Expense detail**
- Expense name + category header
- Supplier phone with tap-to-call button
- Payment schedule list: each payment as a row — label, amount, due date, status pill
- Tap a payment row → inline status change (cycle through statuses)
- Edit button → go to Edit expense screen

**6. Tasks screen**
- Reachable from Event Dashboard
- Task list filtered by current event
- Each task: title, description (truncated), status pill, due date
- Tap task → expand inline or navigate to task detail
- FAB (+) to add task

**7. Add / Edit task**
- Fields: title, description (textarea), status (segmented control: open / in progress / done), due date
- Save → return to Tasks screen

---

**Navigation**

Bottom tab bar (fixed, 56px height) with 3 tabs:
1. Home (events list)
2. (within event context) Dashboard
3. (within event context) Tasks

Back button in header for drill-down screens. No browser back button dependency — all routing is internal JS state.

---

**Technical requirements**

- Single HTML file — no build tools, no bundler, no frameworks, no npm
- Vanilla JS only (ES6+, modules via `<script type="module">`)
- All routing is a simple JS state machine (a `currentView` variable + a `render()` function)
- `localStorage` read/write wrapped in a `Storage` service object with `getEvents()`, `saveEvents()` helpers
- UUID generation via `crypto.randomUUID()`
- Date formatting via `Intl.DateTimeFormat`
- Fullscreen requested on first user interaction (button tap) to work around browser autoplay/fullscreen policies — show a subtle "tap to enter fullscreen" overlay on first load
- No external dependencies except optionally one icon set loaded from CDN (e.g. Lucide icons via unpkg)
- PWA manifest inline or as a `<link>` to a generated manifest — include `display: standalone`, `orientation: portrait`
- The app must work fully offline after first load

---