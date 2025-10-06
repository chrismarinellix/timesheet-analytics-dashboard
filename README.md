# TIMEWARP - Timesheet Analytics Dashboard

A comprehensive, self-contained single-page application for analyzing timesheet data with revenue insights and AI-powered summaries.

## Features

### 📊 Dashboard Tab
- **Employee Hours Breakdown**: View total hours per employee
- **Activity Visualization**: Stacked bar chart showing hours by month and activity
- **Employee Comparison**: Compare up to multiple employees side-by-side
- **Filters**:
  - Filter by Project
  - Filter by Month(s) (multi-select)
  - Compare Employees (multi-select)
- **Statistics**:
  - Total Hours
  - Number of Employees
  - Average Hours per Employee
- **Task Details**: Expandable accordion with detailed task breakdown per employee
- **Comments Toggle**: Show/hide comments column

### 💰 Timesheet Analysis Tab
- **Revenue Analysis**: Understand charged vs not charged hours
- **Fixed vs Hourly Breakdown**: Visual breakdown of work types
- **12-Month Trend**: Line chart showing charged vs not charged percentages over time
- **Detailed Metrics**:
  - Total Hours
  - Charged Hours (with percentage)
  - Not Charged Hours (with percentage)
  - Fixed - Charged
  - Fixed - Not Charged
  - Hourly - Charged
  - Hourly - Not Charged
- **Sortable Data Table**: All timesheet entries with:
  - Date, Employee, Project, Hours, Report Code, Type, Invoiced, Task, Comments
  - Sort by any column
  - Pagination (25/50/100/200 per page)
- **Filters**:
  - Filter by Project
  - Filter by Year(s) (multi-select)
  - Filter by Month(s) (multi-select)

### 🤖 AI-Powered Summary Reports
- **Generate Summary**: Click to create an AI-generated analysis of your timesheet data
- **Insights Include**:
  - Executive summary of the period
  - Key insights on charged vs not charged ratio
  - Analysis of fixed vs hourly mix
  - Recommendations for improving charge rates
  - Notable patterns from comments
- **Export**: Downloads as text file with AI summary and detailed statistics
- **Powered by**: Anthropic Claude API (requires API key)

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Excel file with timesheet data in the expected format

### Installation
1. Download `timesheet_dashboard.html`
2. Open in a web browser
3. That's it! No installation or build process required.

### First Use
1. Open the HTML file in your browser
2. Click "Select Data Source" or use the file selector
3. Choose your Excel timesheet file
4. Data will be cached in your browser for future sessions

### Excel File Format

Your Excel file should have the following columns:

| Column | Index | Field | Description |
|--------|-------|-------|-------------|
| A | 0 | Invoiced | "Yes" or "No" |
| C | 2 | Employee Description | Employee name |
| D | 3 | Account Date | Date in YYYY-MM-DD format |
| H | 7 | Project Description | Project name |
| L | 11 | Activity Description | Task/activity performed |
| M | 12 | Report Code | Internal report code |
| N | 13 | Report Code Description | Description of report code |
| O | 14 | Report Code Type | "Fixed" or "Hourly" |
| R | 17 | Hours | Numeric hours value |
| AJ | 35 | Internal Comments | Comments/notes |

**Note**: The first row should contain headers and will be skipped.

### Configuring AI Summaries

1. Click the "API Settings" button in the header
2. Enter your Anthropic API key (get one from [console.anthropic.com](https://console.anthropic.com/))
3. Click OK to save
4. Your API key is stored locally in your browser

## Usage

### Dashboard Tab

**View Employee Hours:**
1. Select filters (optional):
   - Choose a specific project
   - Select one or more months
2. View the stacked bar chart showing hours by month and activity
3. Expand employee accordions to see detailed task breakdowns

**Compare Employees:**
1. Use the "Compare Employees" filter
2. Select 2-3 employees
3. View side-by-side comparison charts
4. See detailed task tables for each employee

### Timesheet Analysis Tab

**Analyze Revenue:**
1. Select filters:
   - Choose a specific project (optional)
   - Select year(s) (optional)
   - Select month(s) (optional)
2. View statistics cards showing charged vs not charged breakdown
3. Review the 12-month trend chart
4. Examine the fixed vs hourly breakdown chart
5. Scroll down to see detailed data table

**Generate AI Summary:**
1. Configure your API key (one-time setup)
2. Apply filters to focus on a specific period
3. Click "📊 Generate AI Summary Report"
4. Wait for AI processing (10-30 seconds)
5. Report downloads automatically as a text file

**Export Data:**
- Use the AI Summary Report feature to export insights
- Or manually review the sortable table and export to Excel/CSV using browser extensions

## Data Management

### Data Storage
- **IndexedDB**: Data is cached in your browser's IndexedDB
- **Persistence**: Data persists across browser sessions
- **Privacy**: All data stays on your device (no server uploads)

### Changing Data Source
1. Click "Change Data Source" button
2. Select a new Excel file
3. Previous data will be cleared and replaced

### Clearing Data
- Change data source to clear cached data
- Or clear browser data/cache manually

## Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

**Required Features**:
- ES6 JavaScript
- IndexedDB
- Canvas API (for charts)
- FileReader API

## Troubleshooting

### Data Not Loading
- Check that your Excel file matches the expected format
- Ensure column indices are correct (C, D, H, L, M, N, O, R, AJ)
- Check browser console for errors (F12)

### Charts Not Displaying
- Ensure your browser supports Canvas
- Try refreshing the page
- Clear browser cache

### AI Summary Fails
- Verify your API key is correct
- Check your internet connection (required for AI features)
- Ensure you have API credits with Anthropic

### Performance Issues
- Large datasets (10,000+ rows) may take longer to process
- Try filtering to a smaller date range
- Close other browser tabs to free up memory

## Technical Details

### Architecture
- **Framework**: React 18 (functional components)
- **UI Library**: Ant Design 5
- **Charts**: Chart.js 4
- **Excel Parsing**: SheetJS
- **Single File**: Self-contained HTML with inline JavaScript

### Data Processing
- **Client-side Only**: All processing happens in your browser
- **No Server**: No backend required
- **No Build**: No webpack, no npm, no compilation

### Security
- **Local Storage**: API keys stored in browser's localStorage
- **IndexedDB**: Timesheet data stored locally
- **Privacy**: No data sent to external servers (except Anthropic API for summaries)

## Updating the Application

To update to a new version:
1. Download the new `timesheet_dashboard.html` file
2. Replace the old file
3. Refresh your browser
4. Your cached data and settings will be preserved

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on:
- Code modification rules
- Protected sections (DO NOT MODIFY)
- Development workflow
- Testing checklist

See [DO-NOT-MODIFY.md](./DO-NOT-MODIFY.md) for critical sections that should never be changed.

See [ARCHITECTURE.md](./ARCHITECTURE.md) for technical architecture documentation.

## Support

### Documentation
- [Contributing Guidelines](./CONTRIBUTING.md)
- [Architecture Documentation](./ARCHITECTURE.md)
- [Protected Code Sections](./DO-NOT-MODIFY.md)

### Issues
For bugs or feature requests, create an issue with:
- Description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Browser and version

## License

This project is provided as-is for internal use.

## Changelog

### v2.0.0 - Current Version
- ✨ Added Timesheet Analysis tab
- ✨ Added AI-powered summary reports
- ✨ Added 12-month trend visualization
- ✨ Added fixed vs hourly breakdown
- ✨ Added Report Code column support
- ✨ Added Year filter (Analysis tab only)
- ✨ Enhanced data table with sorting
- 🔧 Preserved original Dashboard tab layout
- 📚 Added comprehensive documentation

### v1.0.0 - Original
- ✨ Dashboard with employee hours breakdown
- ✨ Activity visualization
- ✨ Employee comparison
- ✨ Task details with comments
- ✨ Excel file import
- ✨ IndexedDB caching

## Credits

Built with:
- [React](https://react.dev/)
- [Ant Design](https://ant.design/)
- [Chart.js](https://www.chartjs.org/)
- [SheetJS](https://sheetjs.com/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Anthropic Claude API](https://www.anthropic.com/)
