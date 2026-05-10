# localStorage Implementation for Reports & History

## Overview
Reports and history are now stored in the user's browser localStorage automatically when each analysis completes. Users can view, download, and manage their analysis history without needing a server database.

---

## What Gets Saved

### 1. **Reports Storage** (`structai:reports`)
Each completed analysis saves:
```javascript
{
  testId: "TEST-20260510143052-AB12",
  generatedAt: "2026-05-10T14:30:52.000Z",
  result: {
    estimated_lifespan_years: 45.5,
    structural_health_score: 72.3,
    failure_probability_pct: 28.5,
    corrosion_severity: 1.8,
    crack_growth_trend: "Stable",
    maintenance_priority: "Medium",
    structural_risk_level: "Moderate",
    lifespan_graph: { years: [...], health_score: [...] },
    recommendations: ["Rec 1", "Rec 2", ...]
  },
  formData: {
    building_info: {...},
    structural_model: {...},
    environmental_model: {...},
    load_model: {...}
  },
  savedAt: "2026-05-10T14:30:52.000Z"
}
```
- **Storage Limit**: Last 50 reports kept
- **Use**: Complete data for PDF generation and detailed review

### 2. **History Storage** (`structai:analysisHistory`)
Each completed analysis saves a compact entry:
```javascript
{
  testId: "TEST-20260510143052-AB12",
  buildingName: "City Tower A",
  buildingType: "Commercial",
  generatedAt: "2026-05-10T14:30:52.000Z",
  lifespan: 45.5,
  healthScore: 72.3,
  failureProbability: 28.5,
  riskLevel: "Moderate"
}
```
- **Storage Limit**: Last 100 entries kept
- **Use**: Quick lookup and trend viewing without full data

### 3. **Last Result** (`structai:lastPrediction`) - *Existing*
The most recent analysis, for quick restore on page reload.

---

## UI Features

### **Reports Page** 
Access via sidebar → "Reports"

**Features:**
- 📊 Card grid display of all saved reports (50 max)
- 🏢 Shows building name, type, health score, lifespan, risk level
- ⏰ Timestamp for each report
- ⬇️ **Download PDF** button - generates PDF with full details
- 🗑️ **Delete** button - removes individual report
- 🧹 **Clear All** button - delete all reports at once
- 📭 Empty state message when no reports exist

**PDF Export:**
Clicking "Download PDF" generates a professional report with:
- Test ID and building details
- Results summary (lifespan, health, failure probability, risk)
- All recommendations
- Professional formatting

### **History Page**
Access via sidebar → "History"

**Features:**
- 📋 Table view of analysis history (100 max entries)
- Columns: Building | Type | Health | Lifespan | Failure % | Risk Level | Date
- 📊 Color-coded health scores:
  - Green (≥80): Safe
  - Amber (60-80): Moderate
  - Blue (40-60): Risky
  - Red (<40): Critical
- 🗑️ **Delete** button per row
- 🧹 **Clear All** button - remove all history
- 📭 Empty state when no history

---

## Data Flow

### When User Completes Analysis:

```
1. Frontend sends form data to /api/predict-lifespan
    ↓
2. Backend returns prediction with recommendations
    ↓
3. Frontend receives response data.status === 'success'
    ↓
4. Create metadata:
   - testId: "TEST-{timestamp}-{random}"
   - generatedAt: current ISO timestamp
    ↓
5. Save to localStorage:
   
   a) LAST_RESULT_STORAGE_KEY
      └─ {testId, generatedAt, result, formData}
         (for quick restore on page reload)
   
   b) REPORTS_STORAGE_KEY
      └─ Add to beginning of array
      └─ Keep last 50 entries
      └─ Used by Reports page for PDF generation
   
   c) HISTORY_STORAGE_KEY
      └─ Add to beginning of array
      └─ Keep last 100 entries
      └─ Used by History page for quick view
    ↓
6. Show Results page with new analysis
```

---

## Storage Limits & Management

### Why Limits?
- **Browser localStorage typically has 5-10MB limit** per domain
- **50 reports** = ~2-5MB (full data with forms)
- **100 history entries** = ~100KB (compact data only)
- **Automatic overflow** - oldest entries removed when limits exceeded

### Storage Keys Reference:
| Key | Max Entries | Data Size | Purpose |
|-----|------------|-----------|---------|
| `structai:lastPrediction` | 1 | ~100KB | Quick restore |
| `structai:reports` | 50 | ~100-200KB per | Full PDFs + data |
| `structai:analysisHistory` | 100 | ~1-2KB per | Quick lookup |
| **Total Possible** | 151 | ~2-5MB | Safe within browser limits |

### User Can:
- ✅ Delete individual reports/history items
- ✅ Clear all reports at once
- ✅ Clear all history at once
- ✅ Download reports as PDF (permanent)
- ❌ Export to server (not implemented yet)

---

## localStorage API Usage

### Reading Data:
```javascript
// Get all reports
const reports = JSON.parse(localStorage.getItem('structai:reports') || '[]');

// Get analysis history
const history = JSON.parse(localStorage.getItem('structai:analysisHistory') || '[]');

// Get last result
const lastResult = JSON.parse(localStorage.getItem('structai:lastPrediction') || 'null');
```

### Writing Data:
```javascript
// Save new report
const reports = JSON.parse(localStorage.getItem('structai:reports') || '[]');
reports.unshift(newReport);
localStorage.setItem('structai:reports', JSON.stringify(reports.slice(0, 50)));

// Save to history
const history = JSON.parse(localStorage.getItem('structai:analysisHistory') || '[]');
history.unshift(newHistoryEntry);
localStorage.setItem('structai:analysisHistory', JSON.stringify(history.slice(0, 100)));
```

### Deleting Data:
```javascript
// Clear all reports
localStorage.setItem('structai:reports', JSON.stringify([]));

// Clear all history
localStorage.setItem('structai:analysisHistory', JSON.stringify([]));

// Clear single report
const reports = JSON.parse(localStorage.getItem('structai:reports') || '[]');
const filtered = reports.filter((_, i) => i !== indexToDelete);
localStorage.setItem('structai:reports', JSON.stringify(filtered));
```

---

## Code Changes Summary

### Frontend Changes (`Frontend/app/page.jsx`):

1. **New Storage Keys** (Line 11-13):
   ```javascript
   const REPORTS_STORAGE_KEY = 'structai:reports';
   const HISTORY_STORAGE_KEY = 'structai:analysisHistory';
   ```

2. **Enhanced handleRunAnalysis()** (Lines 119-169):
   - Saves prediction to reports array
   - Saves compact entry to history array
   - Maintains limits (50 reports, 100 history)
   - Error handling with console logging

3. **New Reports Component** (Lines 770-850):
   - Loads stored reports from localStorage
   - Displays in card grid
   - PDF export per report
   - Delete and clear functions

4. **New History Component** (Lines 852-950):
   - Loads stored history from localStorage
   - Displays in table format
   - Color-coded risk levels
   - Delete and clear functions

5. **Component Routing** (Line 171-173):
   - Replaced Placeholder for Reports
   - Replaced Placeholder for History

---

## Testing the Implementation

### Step 1: Run Backend & Frontend
```bash
# Terminal 1: Backend
cd Backend
uvicorn main:app --reload

# Terminal 2: Frontend
cd Frontend
npm run dev
```

### Step 2: Complete an Analysis
1. Navigate to http://localhost:3000
2. Go to "New Analysis" page
3. Fill form with test data
4. Click "Run Analysis"
5. View results

### Step 3: Check localStorage
```javascript
// In browser console (F12):
console.log(JSON.parse(localStorage.getItem('structai:reports') || '[]'));
console.log(JSON.parse(localStorage.getItem('structai:analysisHistory') || '[]'));
```

Expected output:
```javascript
// Reports: Array with 1 object
[{
  testId: "TEST-...",
  generatedAt: "2026-05-...",
  result: {...},
  formData: {...},
  savedAt: "2026-05-..."
}]

// History: Array with 1 object
[{
  testId: "TEST-...",
  buildingName: "City Tower A",
  buildingType: "Commercial",
  generatedAt: "2026-05-...",
  lifespan: 45.5,
  healthScore: 72.3,
  failureProbability: 28.5,
  riskLevel: "Moderate"
}]
```

### Step 4: Test Reports Page
1. Click sidebar → "Reports"
2. Should see card with analysis
3. Click "Download PDF" → file downloads
4. Open PDF, verify it contains recommendations

### Step 5: Test History Page
1. Click sidebar → "History"
2. Should see table with 1 entry
3. Complete another analysis
4. History should now show 2 entries

### Step 6: Test Clear Functions
1. In Reports page, click "Clear All"
2. Confirm dialog appears
3. After confirmation, Reports page empty
4. Same for History page

---

## Browser Compatibility

### localStorage Support:
- ✅ Chrome/Edge: 100%
- ✅ Firefox: 100%
- ✅ Safari: 100%
- ✅ Mobile browsers: 95%+

### Storage Persistence:
- ✅ Persists across page reloads
- ✅ Persists across browser restart
- ✅ Deleted when user clears browser cache
- ✅ Separate per domain

---

## Limitations & Known Issues

### Current Limitations:
1. **Local only** - Not synced across devices
2. **No backup** - Lost if user clears browser cache
3. **Size limited** - ~5-10MB per domain
4. **Browser-specific** - Different storage per browser/device
5. **No encryption** - Data stored in plain text (not sensitive)

### Future Enhancements:
- [ ] Export history to CSV
- [ ] Import previous reports
- [ ] Cloud sync option
- [ ] Encrypted storage
- [ ] Database backend integration
- [ ] Email report delivery
- [ ] Schedule recurring analyses
- [ ] Compare multiple reports

---

## API Integration Notes

### Backend Changes (None required)
- ✅ Backend `/api/predict-lifespan` works as-is
- ✅ No database needed for localStorage
- ✅ Future: Could integrate with `/api/generate-report` endpoint

### Frontend-Only Solution
- All storage happens in browser
- No server calls for history/reports
- Fast, instant access
- Works offline

---

## Summary

✅ **Reports** now saved automatically with full analysis data
✅ **History** tracks all analyses in compact format
✅ **PDF Export** available from any saved report
✅ **Delete Management** - remove individual or clear all
✅ **localStorage** automatically manages 50 reports + 100 history entries
✅ **No backend changes** needed - works with existing API

**Result**: Users can now view their complete analysis history and re-download any previous report as PDF, all stored locally in their browser.
