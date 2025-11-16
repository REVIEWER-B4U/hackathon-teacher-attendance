# Timetable Edit Feature - Test Guide

## Overview
The timetable is now **fully editable** with the exact schedule you provided. Changes persist to `localStorage` under key `dpce_timetable_v1`.

---

## How to Test Locally

### 1. **Open the Dashboard**
   - Open `teacher dashboard/index.html` in your browser
   - You should see the dashboard with:
     - Metrics panel (Total Students, Attendance Rate, Pending Grades)
     - Timetable display showing today's schedule for a selected division
     - "Edit Timetable" button (✏️)

### 2. **View the Timetable**
   - Use the **Division Selector** dropdown to switch between Division A, B, or C
   - The schedule below should update to show today's day with periods for that division
   - Periods should match your provided timetable structure

### 3. **Edit the Timetable**
   - Click the **✏️ Edit Timetable** button
   - A modal will open with:
     - **Division** dropdown (A, B, C)
     - **Day** dropdown (Sunday through Saturday)
     - **+ Add Period** button
     - List of periods for the selected day, each with:
       - Time input (editable)
       - Subject input (editable)
       - Remove button

### 4. **Make Changes**
   - **Select a Division & Day** from the dropdowns
   - **Edit existing periods**: Click the time or subject field and modify the text
   - **Add a period**: Click "+ Add Period" (inserts new row with "00:00 - 00:00" and "New Subject")
   - **Remove a period**: Click "Remove" next to any period row

### 5. **Save Changes**
   - Click **"Save Changes"** button at the bottom
   - The modal closes automatically
   - The main dashboard timetable updates to show your changes if you were editing today's schedule
   - Changes are saved to `localStorage` key `dpce_timetable_v1`

### 6. **Verify Persistence**
   - Reload the page (Ctrl+R or Cmd+R)
   - The timetable should still show your edits (loaded from `localStorage`)
   - The timetable will merge your changes with the default schedule structure

---

## Test Scenarios

### Scenario A: Edit Today's Schedule
1. Note today's day (e.g., "Monday")
2. Click "✏️ Edit Timetable"
3. Select Division A and Monday from dropdowns
4. Change a subject from "FPL" to "TEST_FPL"
5. Click "Save Changes"
6. Verify the main dashboard schedule updates to show "TEST_FPL"
7. Reload the page
8. Verify the change persists

### Scenario B: Add a New Period
1. Click "✏️ Edit Timetable"
2. Select Division B and Tuesday
3. Click "+ Add Period"
4. A new row appears with "00:00 - 00:00" and "New Subject"
5. Edit the time to "05:00 - 06:00" and subject to "Extra Class"
6. Click "Save Changes"
7. Reload the page
8. Re-open Edit Timetable and verify the new period exists

### Scenario C: Remove a Period
1. Click "✏️ Edit Timetable"
2. Select Division C and Wednesday
3. Find a period and click its "Remove" button
4. The row disappears
5. Click "Save Changes"
6. Reload and verify the period is gone

### Scenario D: Cancel Without Saving
1. Click "✏️ Edit Timetable"
2. Edit a period (e.g., change time)
3. Click "Cancel" or the close button (✕)
4. The modal closes without saving
5. Reload and verify the change didn't persist

---

## Data Structure
Your timetable is stored as:
```javascript
{
  "A": { "1": {...}, "2": {...}, ... },
  "B": { "1": {...}, "2": {...}, ... },
  "C": { "1": {...}, "2": {...}, ... }
}
```

Where day keys are **0=Sunday, 1=Monday, ... 6=Saturday**.

Each day object contains:
```javascript
{
  "1": {
    "day": "Monday",
    "schedule": [
      { "time": "9:00 - 10:00", "subject": "FPL" },
      { "time": "10:00 - 11:00", "subject": "BEE" },
      ...
    ]
  }
}
```

---

## Browser Console Debug
To inspect the timetable in your browser console (F12):
```javascript
// Load from localStorage
JSON.parse(localStorage.getItem('dpce_timetable_v1'))

// Or load fresh (includes defaults)
loadTimetable()

// Clear to reset to defaults
localStorage.removeItem('dpce_timetable_v1')
```

---

## Important Notes
- The timetable is **merged with defaults** when loaded, so any missing divisions/days fall back to the default structure you provided
- The dashboard shows **today's schedule** for the selected division
- Edits are **instantly saved** to localStorage (no manual "sync" needed)
- The modal uses the exact timetable structure you provided; no modifications to the data format

---

## If Something Doesn't Work
1. Open browser console (F12)
2. Check for any red errors
3. Verify `localStorage` key `dpce_timetable_v1` exists: `localStorage.keys()`
4. Try clearing localStorage and reloading: `localStorage.clear()`
5. Provide the console errors and I'll fix it

---

**You're all set!** The timetable is now fully editable and ready to use. 🎉
