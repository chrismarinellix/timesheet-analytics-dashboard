# 🚨 DO NOT MODIFY - Protected Code Sections

## Critical: Dashboard Tab Layout

### ❌ NEVER CHANGE THIS SECTION

**File**: `timesheet_dashboard.html`
**Location**: Lines ~1290-1372 (Dashboard Tab Filters)

**Original Structure** (MUST BE PRESERVED):
```jsx
<TabPane tab="Dashboard" key="1">
    {/* Filters */}
    <Card className="mb-6 shadow-sm">
        <Row gutter={16}>
            <Col span={8}>  {/* ← MUST BE 8, NOT 6 */}
                <div className="mb-2 font-semibold text-gray-700">Filter by Project</div>
                <Select ... />
            </Col>
            <Col span={8}>  {/* ← MUST BE 8, NOT 6 */}
                <div className="mb-2 font-semibold text-gray-700">Filter by Month(s)</div>
                <Select mode="multiple" ... />
            </Col>
            <Col span={8}>  {/* ← MUST BE 8, NOT 6 */}
                <div className="mb-2 font-semibold text-gray-700">Compare Employees</div>
                <Select mode="multiple" ... />
            </Col>
        </Row>
        {/* NO YEAR FILTER ON DASHBOARD TAB */}
        <Row gutter={16} className="mt-4">
            <Col span={8}>
                <Space>
                    <span className="font-semibold text-gray-700">Show Comments:</span>
                    <Switch ... />
                </Space>
            </Col>
        </Row>
    </Card>

    {/* Statistics - 3 cards with span={8} */}
    <Row gutter={16} className="mb-6">
        <Col span={8}>
            <Card className="shadow-sm">
                <Statistic title="Total Hours" ... />
            </Card>
        </Col>
        <Col span={8}>
            <Card className="shadow-sm">
                <Statistic title="Employees" ... />
            </Card>
        </Col>
        <Col span={8}>
            <Card className="shadow-sm">
                <Statistic title="Average Hours/Employee" ... />
            </Card>
        </Col>
    </Row>
    ...
</TabPane>
```

### Why This Matters

1. **User Expectations**: Dashboard tab should work exactly as it did before
2. **Layout Consistency**: 3 columns (8-8-8) is the original design
3. **Filter Logic**: Dashboard uses only Month filter, NOT Year filter
4. **Statistics Cards**: 3 cards, not 4

### What You CAN'T Do

❌ Change `Col span={8}` to `Col span={6}`
❌ Add a "Filter by Year(s)" dropdown to Dashboard
❌ Remove or reorder filters (Project, Month, Compare Employees)
❌ Change the Statistics cards layout
❌ Modify the existing chart types or table structure

### What You CAN Do

✅ Add new tabs (like Timesheet Analysis)
✅ Modify the Timesheet Analysis tab freely
✅ Add new features to Analysis tab
✅ Fix bugs in Dashboard (without changing layout)

## Protected State Variables

### Dashboard-Only State (DO NOT MODIFY USAGE)

```javascript
const [selectedMonths, setSelectedMonths] = useState([])
const [selectedProject, setSelectedProject] = useState('all')
const [compareEmployees, setCompareEmployees] = useState([])
const [showComments, setShowComments] = useState(true)
```

**Rules**:
- These are used ONLY for Dashboard tab
- Do NOT remove them
- Do NOT change default values
- Do NOT add to these in Dashboard filter UI

### Year Filter State (Analysis Tab Only)

```javascript
const [selectedYears, setSelectedYears] = useState([])
```

**Rules**:
- Use ONLY in Timesheet Analysis tab
- Do NOT add to Dashboard tab
- Keep it separate from Dashboard filters

## Protected Data Processing

### Dashboard `processedData` (DO NOT MODIFY)

**Location**: Lines ~340-425

```javascript
const processedData = useMemo(() => {
    let filtered = [...data];

    // Filter by months (multiple) - NO YEAR FILTER
    if (selectedMonths.length > 0) {
        filtered = filtered.filter(d => {
            const recordMonth = d.date.substring(0, 7);
            return selectedMonths.includes(recordMonth);
        });
    }

    // Filter by project
    if (selectedProject !== 'all') {
        filtered = filtered.filter(d => d.project === selectedProject);
    }

    // Group by employee
    const grouped = {};
    filtered.forEach(record => {
        if (!grouped[record.employee]) {
            grouped[record.employee] = {
                employee: record.employee,
                hours: 0,
                tasks: []
            };
        }
        grouped[record.employee].hours += record.hours;
        grouped[record.employee].tasks.push({
            date: record.date,
            hours: record.hours,
            task: record.task,
            comments: record.comments,
            project: record.project,
            reportCode: record.reportCode,
            reportCodeDesc: record.reportCodeDesc,
            reportCodeType: record.reportCodeType,
            invoiced: record.invoiced
        });
    });

    return Object.values(grouped).sort((a, b) => b.hours - a.hours);
}, [data, selectedMonths, selectedProject]);
```

**Why Protected**:
- Dashboard depends on this exact structure
- Tables and charts expect this format
- Changing it breaks existing functionality

**What You Can't Do**:
❌ Add `selectedYears` to dependencies
❌ Change the grouping logic
❌ Modify the task object structure
❌ Change the sort order

## Protected Excel Column Mapping

**Location**: Lines ~196-217

```javascript
const record = {
    employee: String(row[2] || '').trim(),           // Column C
    date: formatExcelDate(row[3]),                   // Column D
    hours: parseFloat(row[17] || 0),                 // Column R
    task: String(row[11] || '').trim(),              // Column L
    comments: String(row[35] || '').trim(),          // Column AJ
    project: String(row[7] || '').trim(),            // Column H
    reportCode: String(row[12] || '').trim(),        // Column M
    reportCodeDesc: String(row[13] || '').trim(),    // Column N
    reportCodeType: String(row[14] || '').trim(),    // Column O
    invoiced: String(row[0] || '').trim()            // Column A
};
```

**Why Protected**:
- Matches actual Excel file structure
- Changing indices breaks data loading
- Users depend on these specific columns

**What You Can't Do**:
❌ Change column indices (e.g., row[2] to row[3])
❌ Remove any fields
❌ Change field names (breaks downstream code)

**What You CAN Do**:
✅ Add NEW fields (e.g., `row[20]` for a new column)
✅ Add validation logic
✅ Improve error handling

## Protected Chart Implementations

### Main Stacked Bar Chart (Dashboard)

**Location**: Lines ~566-690

**Why Protected**:
- Core Dashboard visualization
- Users rely on this specific chart type
- Changing it changes the entire Dashboard experience

**What You Can't Do**:
❌ Change from stacked bar to another type
❌ Modify the activity-based color coding
❌ Change the month grouping logic
❌ Remove the chart

**What You CAN Do**:
✅ Fix rendering bugs
✅ Improve performance
✅ Add tooltips or labels

## How to Verify Original State

Before making ANY changes:

```bash
# Check original file structure
git show HEAD:timesheet_dashboard.html > original.html

# Compare specific sections
git show HEAD:timesheet_dashboard.html | grep -A 80 "Filter by Project"

# See what changed
git diff timesheet_dashboard.html
```

## Rollback Procedure

If you accidentally modified protected sections:

```bash
# Restore entire file from git
git checkout HEAD -- timesheet_dashboard.html

# Or restore from a backup
cp timesheet_dashboard.html.backup timesheet_dashboard.html
```

## Summary Checklist

Before committing changes, verify:

- [ ] Dashboard tab has 3 filter columns (span={8} each)
- [ ] Dashboard filters are: Project, Month(s), Compare Employees
- [ ] NO Year filter on Dashboard tab
- [ ] Dashboard Statistics has 3 cards (span={8} each)
- [ ] `processedData` logic unchanged
- [ ] Column mapping indices unchanged
- [ ] Main stacked bar chart type unchanged
- [ ] No breaking changes to existing functionality

## Questions?

If unsure whether a change affects protected sections:
1. Check git history
2. Review this document
3. **Ask the user before proceeding**

**When in doubt, don't modify. Ask first.**
