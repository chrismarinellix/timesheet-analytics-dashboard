# Contributing Guidelines

## Code Modification Rules

### ⚠️ CRITICAL: Do Not Modify Without Permission

The following sections of the codebase should **NEVER** be modified without explicit user approval:

1. **Dashboard Tab Filter Layout**
   - Original layout: 3 columns (8-8-8 spans)
   - Filter order: Project, Month(s), Compare Employees
   - Do NOT add Year filter to Dashboard tab
   - Do NOT change column spans

2. **Original Data Processing Logic**
   - Employee grouping and aggregation
   - Task detail structure
   - Chart rendering for Dashboard tab

3. **Existing Visualizations**
   - Stacked bar chart (Hours by Month and Activity)
   - Employee comparison charts
   - Statistics cards on Dashboard

### ✅ Safe Modification Areas

You may modify or extend:

1. **Timesheet Analysis Tab**
   - Filters, charts, tables specific to this tab
   - AI summary generation
   - Export functionality

2. **New Features**
   - Additional tabs (with user approval)
   - New data fields (that don't break existing functionality)
   - Styling and UI improvements (that don't change layout)

3. **Bug Fixes**
   - Performance improvements
   - Error handling
   - Data validation

## Development Workflow

### Before Making Changes

1. **Check Git History**
   ```bash
   git show HEAD:timesheet_dashboard.html | grep -A 50 "section-to-modify"
   ```

2. **Create Backup**
   ```bash
   git stash
   # or
   cp timesheet_dashboard.html timesheet_dashboard.html.backup
   ```

3. **Verify Original State**
   - Read the file first
   - Understand the current implementation
   - Identify dependencies

### Making Changes

1. **Preserve Original Structure**
   - Match indentation exactly
   - Keep original variable names
   - Maintain comment blocks

2. **Add New Features Separately**
   - Create new functions/components
   - Don't modify existing ones unless necessary
   - Use feature flags for conditional features

3. **Test Thoroughly**
   - Test Dashboard tab (should work exactly as before)
   - Test new Timesheet Analysis tab
   - Test with real data file

### Code Style

1. **Indentation**: Use 4 spaces (match existing)
2. **Comments**: Keep existing comments, add new ones for new features
3. **Variable Names**: Use camelCase, be descriptive
4. **Component Structure**: Follow React best practices

## Specific Component Guidelines

### Dashboard Tab
```javascript
// ✅ CORRECT: Original 3-column layout
<Row gutter={16}>
    <Col span={8}>Filter by Project</Col>
    <Col span={8}>Filter by Month(s)</Col>
    <Col span={8}>Compare Employees</Col>
</Row>

// ❌ WRONG: Modified layout (4 columns)
<Row gutter={16}>
    <Col span={6}>Filter by Project</Col>
    <Col span={6}>Filter by Year(s)</Col>  // Don't add this!
    <Col span={6}>Filter by Month(s)</Col>
    <Col span={6}>Compare Employees</Col>
</Row>
```

### Data Loading
- **DO NOT** change column mapping indices
- **DO NOT** modify `processedData` structure for Dashboard
- **DO** create separate data processing for new features

### State Management
- Keep existing state variables for Dashboard
- Add new state variables for new features
- Use descriptive names

## Testing Checklist

Before committing changes:

- [ ] Dashboard tab looks exactly as before
- [ ] Dashboard filters work (Project, Month, Compare Employees)
- [ ] Dashboard charts render correctly
- [ ] Dashboard statistics are accurate
- [ ] Timesheet Analysis tab works as expected
- [ ] No console errors
- [ ] Data loads from Excel file
- [ ] IndexedDB caching works

## Documentation

When adding new features:

1. Update `README.md` with feature description
2. Update `ARCHITECTURE.md` with technical details
3. Add inline comments for complex logic
4. Document any new dependencies

## Git Commit Messages

Use conventional commits:

- `feat:` New feature
- `fix:` Bug fix
- `refactor:` Code refactoring (no behavior change)
- `docs:` Documentation changes
- `style:` Formatting changes
- `test:` Adding tests

Example:
```
feat: add Timesheet Analysis tab with charge/no-charge breakdown

- Added new tab for revenue analysis
- Includes 12-month trend chart
- AI-powered summary generation
- Preserved original Dashboard tab layout
```

## Need Help?

If you're unsure about a change:
1. Ask the user first
2. Check git history: `git log --oneline`
3. Review this document
4. Create a backup before proceeding
