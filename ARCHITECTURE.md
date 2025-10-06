# Architecture Documentation

## System Overview

TIMEWARP is a single-page application (SPA) for timesheet analytics and revenue insights. It processes Excel timesheet data and provides two main views: Dashboard and Timesheet Analysis.

## Technology Stack

- **Frontend Framework**: React 18 (via CDN)
- **UI Library**: Ant Design 5.11.5
- **Styling**: Tailwind CSS
- **Charts**: Chart.js 4.4.0
- **Excel Parsing**: SheetJS (xlsx 0.20.1)
- **Data Storage**: IndexedDB (browser-based)
- **AI Integration**: Anthropic Claude API (optional)

## Architecture Pattern

**Pattern**: Single-file React application with functional components and hooks

**Why Single-file**:
- Simple deployment (no build process)
- Easy to share and distribute
- All dependencies via CDN
- Works offline after initial load (with cached data)

## Data Flow

```
Excel File → FileReader → SheetJS Parser → Transform → State
                                                          ↓
                                               IndexedDB (cache)
                                                          ↓
                                          useMemo (data processing)
                                                          ↓
                                               React Components
                                                          ↓
                                                   Charts/Tables
```

## Component Structure

### Main App Component

```javascript
App()
  ├── State Management (useState)
  ├── Data Loading (useEffect)
  ├── Data Processing (useMemo)
  │   ├── processedData (Dashboard)
  │   ├── timesheetAnalysisData (Analysis tab)
  │   └── monthlyTrendData (12-month trend)
  ├── Chart Effects (useEffect)
  │   ├── Main stacked bar chart
  │   ├── Comparison charts
  │   ├── Trend chart
  │   └── Charge breakdown chart
  └── Render
      ├── Header
      ├── API Modal
      └── Tabs
          ├── Dashboard Tab
          └── Timesheet Analysis Tab
```

## Data Structure

### Excel Column Mapping

```javascript
Column A (index 0)  → invoiced         // "Yes"/"No"
Column C (index 2)  → employee         // Employee name
Column D (index 3)  → date             // YYYY-MM-DD
Column H (index 7)  → project          // Project name
Column L (index 11) → task             // Activity description
Column M (index 12) → reportCode       // Report code
Column N (index 13) → reportCodeDesc   // Report code description
Column O (index 14) → reportCodeType   // "Fixed"/"Hourly"
Column R (index 17) → hours            // Numeric hours
Column AJ (index 35)→ comments         // Internal comments
```

### Data Models

#### Raw Record
```javascript
{
  employee: string,
  date: string,           // YYYY-MM-DD
  hours: number,
  task: string,
  comments: string,
  project: string,
  reportCode: string,
  reportCodeDesc: string,
  reportCodeType: string, // "Fixed" or "Hourly"
  invoiced: string        // "Yes" or "No"
}
```

#### Processed Data (Dashboard)
```javascript
{
  employee: string,
  hours: number,
  tasks: [
    {
      date: string,
      hours: number,
      task: string,
      comments: string,
      project: string,
      reportCode: string,
      reportCodeDesc: string,
      reportCodeType: string,
      invoiced: string
    }
  ]
}
```

#### Analysis Data
```javascript
{
  all: Record[],          // All filtered records
  categorized: {
    charged: {
      fixed: Record[],
      hourly: Record[]
    },
    notCharged: {
      fixed: Record[],
      hourly: Record[]
    }
  },
  stats: {
    totalHours: number,
    chargedHours: number,
    notChargedHours: number,
    fixedHours: number,
    hourlyHours: number,
    chargedFixed: number,
    chargedHourly: number,
    notChargedFixed: number,
    notChargedHourly: number
  }
}
```

## State Management

### Core State Variables

```javascript
// Data
const [data, setData] = useState([])                    // Raw data from Excel
const [loading, setLoading] = useState(true)            // Loading state

// Dashboard Filters (ORIGINAL - DO NOT MODIFY)
const [selectedMonths, setSelectedMonths] = useState([])
const [selectedProject, setSelectedProject] = useState('all')
const [compareEmployees, setCompareEmployees] = useState([])
const [showComments, setShowComments] = useState(true)

// Analysis Filters (ADDED - SAFE TO MODIFY)
const [selectedYears, setSelectedYears] = useState([])  // Used only in Analysis tab

// UI State
const [activeTab, setActiveTab] = useState('1')         // '1' = Dashboard, '2' = Analysis
const [dataSource, setDataSource] = useState('')        // File name
const [lastReadTime, setLastReadTime] = useState('')    // Timestamp
const [showFileSelector, setShowFileSelector] = useState(false)
const [showApiModal, setShowApiModal] = useState(false)
const [generatingSummary, setGeneratingSummary] = useState(false)

// API Configuration
const [apiKey, setApiKey] = useState(localStorage.getItem('anthropicApiKey') || '')
```

### Chart Refs

```javascript
const chartRef = useRef(null)                   // Main stacked bar chart
const chartInstance = useRef(null)
const comparisonChartRefs = useRef([])          // Employee comparison charts
const comparisonChartInstances = useRef([])
const chargeChartRef = useRef(null)             // Fixed vs Hourly breakdown
const chargeChartInstance = useRef(null)
const trendChartRef = useRef(null)              // 12-month trend
const trendChartInstance = useRef(null)
```

## Data Processing Pipeline

### 1. File Loading
```javascript
loadDataFromFile(file)
  → FileReader.readAsArrayBuffer()
  → XLSX.read()
  → XLSX.utils.sheet_to_json()
  → Transform to Record[]
  → setData()
  → saveToIndexedDB()
```

### 2. Dashboard Processing (useMemo)
```javascript
processedData = useMemo(() => {
  1. Filter by selectedMonths
  2. Filter by selectedProject
  3. Group by employee
  4. Aggregate hours per employee
  5. Collect tasks array per employee
  6. Sort by hours descending
  return grouped[]
}, [data, selectedMonths, selectedProject])
```

### 3. Analysis Processing (useMemo)
```javascript
timesheetAnalysisData = useMemo(() => {
  1. Filter by selectedYears, selectedMonths, selectedProject
  2. Categorize by invoiced (Yes/No)
  3. Categorize by reportCodeType (Fixed/Hourly)
  4. Calculate statistics
  return { all, categorized, stats }
}, [data, selectedYears, selectedMonths, selectedProject])
```

### 4. Trend Processing (useMemo)
```javascript
monthlyTrendData = useMemo(() => {
  1. Get last 12 months from all data
  2. For each month:
     - Calculate charged hours
     - Calculate not charged hours
     - Calculate percentages
  return trendData[]
}, [data])
```

## Chart Implementation

### Main Stacked Bar Chart (Dashboard)
- **Type**: Stacked Bar
- **X-axis**: Months
- **Y-axis**: Hours
- **Datasets**: One per activity/task
- **Colors**: HSL color generation based on activity index

### Comparison Charts (Dashboard)
- **Type**: Stacked Bar
- **Purpose**: Compare selected employees
- **One chart per employee**: Individual breakdown

### Trend Chart (Analysis)
- **Type**: Line
- **X-axis**: Last 12 months
- **Y-axis**: Percentage (0-100%)
- **Datasets**: Charged % and Not Charged %
- **Colors**: Green (charged), Red (not charged)

### Charge Breakdown Chart (Analysis)
- **Type**: Grouped Bar
- **X-axis**: Fixed, Hourly
- **Y-axis**: Hours
- **Datasets**: Charged, Not Charged

## IndexedDB Schema

```javascript
Database: 'TimewarpDB'
Version: 1
Store: 'timesheetData' (no indexes)

Keys:
- 'timesheetData'      → Record[]
- 'selectedDataSource' → string (filename)
- 'lastReadTime'       → string (timestamp)
```

## API Integration

### Anthropic Claude API

**Endpoint**: `https://api.anthropic.com/v1/messages`

**Authentication**: API key stored in localStorage

**Usage**: Generate AI summary report

**Request**:
```javascript
{
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 2000,
  messages: [{
    role: 'user',
    content: prompt  // Contains stats and sample comments
  }]
}
```

**Response**: AI-generated summary exported as text file

## Performance Considerations

1. **useMemo**: Prevents unnecessary recalculations
2. **IndexedDB**: Large datasets cached locally
3. **Chart Cleanup**: Destroy old chart instances before creating new ones
4. **Pagination**: Tables support 25/50/100/200 rows per page

## Browser Compatibility

- **Modern browsers**: Chrome, Firefox, Safari, Edge
- **Requirements**:
  - ES6 support
  - IndexedDB support
  - Canvas support (for charts)
  - FileReader API

## Security Considerations

1. **API Key Storage**: localStorage (client-side only)
2. **Data Privacy**: All processing happens in browser
3. **No Server**: No data sent to external servers (except Anthropic API for summaries)
4. **Excel Parsing**: SheetJS handles malformed files safely

## Future Extension Points

### Safe to Add
- New tabs (alongside Dashboard and Analysis)
- Additional chart types in Analysis tab
- More export formats
- Custom date range pickers
- Advanced filtering options

### Requires Approval
- Modifying Dashboard tab layout
- Changing existing data processing logic
- Removing or renaming existing features
- Changing column mappings

## Deployment

**Steps**:
1. Host `timesheet_dashboard.html` on web server or file system
2. Open in browser
3. Select Excel file
4. Data cached in IndexedDB for subsequent sessions

**No build process required** - it's a self-contained HTML file.

## Debugging

**Enable console logging**:
```javascript
console.log('Loaded N records from Excel file')
console.log('Unique projects:', projects)
console.log('Unique months:', months)
```

**Check IndexedDB**:
- Browser DevTools → Application → IndexedDB → TimewarpDB

**Check Chart Instances**:
- Console: `chartInstance.current`
- Verify cleanup in useEffect return functions
