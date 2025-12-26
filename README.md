# Weekly QA Report Automation - n8n Workflow

Automated weekly QA reporting system that fetches Jira issues and bugs, generates comprehensive reports, and exports to Google Sheets.

## 📋 Overview

This n8n workflow automates the generation of weekly QA reports by:
- Fetching Jira issues and bugs updated in the last 7 days
- Processing and categorizing tasks by assignee, project, and status
- Generating bug tracking statistics with severity analysis
- Creating detailed Excel/Google Sheets reports with multiple sheets
- Automatically scheduling reports every Monday at 9 AM

## 🎯 Features

### Report Sheets Generated:
1. **Bug Tracking** - All bugs with severity, priority, status, and assignments
2. **Task Details** - Individual task breakdown with hours spent and completion %
3. **Member Summary** - QA member performance statistics
4. **Project Dashboard** - Project-wise task distribution and team analytics

### Metrics Tracked:
- Task completion rates by QA member
- Hours spent per task/project
- Bug severity distribution (Critical, Major, Minor)
- Project-wise testing breakdown (Manual, Automation, Bug Verification)
- Blocked vs In Progress vs Completed tasks

## 🚀 Setup Instructions

### Prerequisites
- n8n instance (self-hosted or cloud)
- Jira Software Cloud account with API access
- Google Sheets API credentials (for export)

### Installation

1. **Import the Workflow**
   ```bash
   # In n8n, go to Workflows > Import from File
   # Upload: Weekly_QA_Report_from_Jira_SANITIZED.json
   ```

2. **Configure Credentials**
   
   a. **Jira Credentials:**
   - Go to Settings > Credentials
   - Add new credential: Jira Software Cloud API
   - Enter your Jira domain, email, and API token
   - Name it (e.g., "Jira SW Cloud account")

   b. **Google Sheets Credentials:**
   - Add new credential: Google Sheets OAuth2 API
   - Complete OAuth authentication flow

3. **Update Jira URL**
   
   In the "HTTP Request" node, replace the placeholder:
   ```
   https://your-jira-domain.atlassian.net/rest/api/3/project/search
   ```
   
   Examples:
   - `https://acme-corp.atlassian.net/rest/api/3/project/search`
   - `https://mycompany.atlassian.net/rest/api/3/project/search`
   
   Or if using Jira Server/Data Center:
   - `https://jira.yourcompany.com/rest/api/3/project/search`

4. **Customize the Schedule**
   
   In the "Weekly Schedule" trigger node:
   - Default: Every Monday at 9 AM
   - Modify `triggerAtDay` and `triggerAtHour` as needed

5. **Test the Workflow**
   ```
   Click "Execute Workflow" to test
   Verify data is fetched from Jira
   Check Google Sheet creation
   ```

## 📊 Workflow Structure

```
Weekly Schedule (Trigger)
    ↓
HTTP Request (Get Jira Projects)
    ↓
Code in JavaScript (Process Project Keys)
    ↓
    ├─→ Get Jira Issues → Process Issues ─┐
    │                                      ↓
    └─→ Get Bugs → Process Bugs ──────→ Merge Data
                                           ↓
                                    Generate Summary
                                           ↓
                                    Generate Excel
                                           ↓
                                    Create Google Sheet
                                           ↓
                                    Append Data to Sheets
```

## 🔧 Customization

### Modify JQL Queries
In "Get Jira Issues" and "Get Bugs" nodes, update the JQL:
```javascript
// Current: All projects updated in last 7 days
"jql": "project = \"{{ $json.projectKey }}\" AND updated >= -7d"

// Custom: Specific project and timeframe
"jql": "project = MYPROJECT AND updated >= -14d"
```

### Add Custom Fields
In the HTTP Request options, add Jira custom fields:
```javascript
"fields": "key,summary,status,priority,assignee,customfield_XXXXX"
```

### Modify Report Sheets
Edit the "Generate Excel" node JavaScript code to customize:
- Column names
- Calculated metrics
- Sheet structure

## 📝 Notes

- **Credential IDs** in the workflow are references only - you'll need to set up your own credentials
- **Rate Limits**: Be mindful of Jira API rate limits for large projects
- **Data Privacy**: This workflow doesn't store credentials - only references them

## 🤝 Contributing

Feel free to fork and customize this workflow for your needs!

## 📄 License

MIT License - feel free to use and modify

## 🐛 Troubleshooting

**Issue: "Credential not found"**
- Solution: Set up Jira and Google Sheets credentials in n8n

**Issue: "No data returned from Jira"**
- Check JQL query matches your Jira projects
- Verify API token has correct permissions
- Ensure date range includes recent updates

**Issue: "Google Sheet creation fails"**
- Verify Google Sheets OAuth is properly configured
- Check API quotas haven't been exceeded

---

Built for automated QA reporting with ❤️