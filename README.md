# Timesheet Analytics Dashboard

Interactive web-based dashboard for analyzing employee timesheet data with visual charts and detailed breakdowns.

## Features

- **Stacked Bar Charts**: Visualize hours per month with activities shown in different colors
- **Project Filtering**: Filter data by specific projects
- **Multi-Month Selection**: Select multiple months to analyze
- **Employee Comparison**: Compare multiple employees side-by-side
- **Comments Toggle**: Show/hide internal comments column
- **Task Details**: Expandable sections showing detailed task breakdown for each employee

## Tech Stack

- React 18
- Ant Design 5
- Chart.js 4
- Tailwind CSS
- Day.js

## Setup

1. Ensure you have your Excel data file (`PT.xlsx`) in the same directory
2. Run the Python script to generate `embedded_data.js`:
   ```bash
   python3 generate_data.py
   ```
3. Open `timesheet_dashboard.html` in your web browser

## Data Structure

The dashboard expects timesheet data with:
- **Column C**: Employee names
- **Column D**: Work dates
- **Column S**: Hours worked
- **Column M**: Task/Activity descriptions
- **Column 36**: Internal comments
- **Column I**: Project descriptions

## Usage

1. **Filter by Project**: Select a project from the dropdown to filter all data
2. **Select Months**: Choose one or more months to analyze specific time periods
3. **Compare Employees**: Select multiple employees to see side-by-side comparisons
4. **Toggle Comments**: Use the switch to show/hide the comments column in tables
5. **View Details**: Click on employee panels to expand and see detailed task breakdowns

## Chart Visualization

- **X-Axis**: Months
- **Y-Axis**: Hours worked
- **Colors**: Each activity/task type is shown in a unique color
- **Stacked Bars**: All activities for a month are stacked together

## Files

- `timesheet_dashboard.html` - Main dashboard application
- `embedded_data.js` - Processed timesheet data (generated from Excel)
- `.gitignore` - Git ignore rules

## Notes

- The dashboard runs entirely in the browser, no server required
- Data is embedded directly in JavaScript for performance
- All charts update dynamically based on filter selections