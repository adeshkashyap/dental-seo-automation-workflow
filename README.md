# Dental Multi-Location SEO Automation Workflow

A comprehensive n8n automation workflow for managing SEO tasks across 5 dental clinic locations with 5 specialties each. This workflow automates data collection, analysis, task management, and team notifications.

## Overview

This workflow runs every 24 hours and:
- Collects SEO data from Google Search Console, GA4, and SEMrush/Ahrefs
- Cleans and normalizes data by location and specialty
- Applies dentistry-specific SEO analysis logic
- Classifies and routes tasks to appropriate team members
- Manages tasks in Google Sheets with deduplication
- Sends intelligent Slack notifications

## Features

### Data Collection
- **Google Search Console**: Keyword and page performance metrics
- **GA4**: Appointment conversions, CTR, bounce rate
- **SEMrush/Ahrefs**: Keyword clusters, visibility scores, health metrics

### SEO Analysis
- **YMYL Page Monitoring**: Flags sharp CTR/conversion drops on emergency and implants pages
- **Keyword Cluster Detection**: Identifies emerging keyword clusters, especially for pediatric specialty
- **Cannibalization Detection**: Identifies duplicate content risks across locations
- **Conversion Monitoring**: Tracks appointment request drops as critical SEO flags
- **Position & CTR Analysis**: Monitors ranking drops and CTR declines

### Task Management
- **Priority Classification**:
  - **High**: CTR drop >20%, position drop >3 spots, significant conversion decline
  - **Medium**: Impression surge with moderate CTR impact, meta mismatch but stable conversions
  - **Low**: Routine internal linking, minor opportunity shifts
- **Smart Routing**:
  - **Manager**: High-priority YMYL drops, severe conversion issues
  - **Writer**: CTR drops, position drops, impression surges
  - **VA**: Cannibalization issues, keyword clusters, linking tasks

### Deduplication
- Checks Google Sheets for existing tasks
- Prevents duplicate alerts within 14 days
- Only creates tasks for new, unique issues

### Notifications
- Specialty-specific Slack channels:
  - `#seo-emergency`
  - `#seo-implants`
  - `#seo-pediatric`
  - `#seo-cosmetic`
  - `#seo-invisalign`
- Priority-based routing
- Alert noise reduction (low-priority tasks only sent if 3+ items)

### Error Handling
- Retry logic with exponential backoff for API timeouts
- Rate limit handling with automatic delays
- Fallback data handling for missing sources
- Regex normalization for inconsistent naming
- Sheets API conflict handling
- Alternative notification channels for Slack failures

## Setup Instructions

### Prerequisites
1. n8n instance (cloud or self-hosted)
2. Google Search Console access
3. GA4 property access
4. SEMrush or Ahrefs API access
5. Google Sheets with task pipeline
6. Slack workspace with appropriate channels

### Environment Variables

Set these in your n8n environment:

```bash
GSC_SITE_URL=https://example.com
GA4_PROPERTY_ID=123456789
SEMRUSH_API_URL=https://api.semrush.com
SEMRUSH_PROJECT_ID=your-project-id
GOOGLE_SHEETS_TASK_PIPELINE_ID=your-sheet-id
```

### Google Sheets Setup

Create a Google Sheet with two tabs:

**Tab 1: "Tasks"**
Headers (Row 1):
- URL
- Location
- Specialty
- Issue
- Fix Recommendation
- Priority
- Assignee
- Notes
- Last Updated
- Created At
- Status

**Tab 2: "Error Log"**
Headers (Row 1):
- Timestamp
- Error
- Retry Count
- Handled

### Slack Channels

Create the following Slack channels (or update channel names in the workflow):
- `#seo-emergency`
- `#seo-implants`
- `#seo-pediatric`
- `#seo-cosmetic`
- `#seo-invisalign`
- `#seo-alerts` (for error notifications)

### n8n Credentials Setup

1. **Google Search Console**: OAuth2 authentication
   - Create OAuth2 credentials in Google Cloud Console
   - Grant Search Console API access

2. **Google Analytics (GA4)**: OAuth2 authentication
   - Use same OAuth2 credentials
   - Grant Analytics API access

3. **Google Sheets**: OAuth2 authentication
   - Use same OAuth2 credentials
   - Grant Sheets API access

4. **SEMrush/Ahrefs**: API Key authentication
   - Get API key from your SEMrush/Ahrefs account
   - Configure in HTTP Request node

5. **Slack**: Access Token authentication
   - Create Slack app
   - Generate Bot User OAuth Token
   - Grant `chat:write` scope

### Import Workflow

1. Open n8n
2. Click "Workflows" → "Import from File"
3. Select `dental-seo-automation-workflow.json`
4. Configure all credentials for each node
5. Update environment variables
6. Test the workflow manually before enabling schedule

### Customization

#### Clinic Locations
Update in "Initialize Constants" node:
```javascript
const CLINICS = [
  { name: 'Your Clinic 1', slug: 'clinic-1-slug' },
  // ... add your 5 clinics
];
```

#### Specialties
Update in "Initialize Constants" node:
```javascript
const SPECIALTIES = [
  { name: 'Emergency', slug: 'emergency' },
  // ... add your 5 specialties
];
```

#### Baseline Thresholds
Update in "SEO Analysis" node:
```javascript
const BASELINE_CTR = 0.05; // Adjust based on your average CTR
const BASELINE_CONVERSION = 10; // Adjust based on your average conversions
```

#### Priority Rules
Modify thresholds in "Classify Tasks" node to match your business needs.

## Workflow Structure

```
Schedule Trigger (24h)
  ↓
Initialize Constants
  ↓
Parallel Data Collection:
  ├─ GSC: Query Performance
  ├─ GSC: Page Performance
  ├─ GA4: Metrics
  └─ SEMrush: Keywords
  ↓
Merge Data Sources
  ↓
Clean & Normalize Data
  ↓
SEO Analysis
  ↓
Classify Tasks
  ↓
Read Existing Tasks (from Sheets)
  ↓
Deduplicate Tasks
  ↓
Check Tasks Exist
  ├─ Yes → Write Tasks to Sheets
  └─ No → Skip
  ↓
Prepare Slack Notifications
  ↓
Route by Priority
  ├─ High → Slack: High Priority
  ├─ Medium → Slack: Medium Priority
  └─ Low → Slack: Low Priority
```

## Error Handling Flow

All nodes have error outputs connected to:
```
Error Handler
  ├─ Retry Delay (if retryable)
  │   └─ Loop back to Initialize Constants
  ├─ Slack Error Fallback
  └─ Log Error to Sheets
```

## Monitoring

### Check Workflow Execution
- View execution history in n8n
- Check Google Sheets "Error Log" tab for failures
- Monitor Slack `#seo-alerts` for critical errors

### Task Management
- Review tasks in Google Sheets "Tasks" tab
- Filter by priority, assignee, or status
- Update status to "closed" when resolved

## Troubleshooting

### API Rate Limits
- The workflow includes automatic retry with exponential backoff
- If persistent, increase delay in "Retry Delay" node
- Consider reducing data collection frequency

### Missing Data
- Check API credentials are valid
- Verify date ranges are correct
- Review error logs in Sheets

### Duplicate Tasks
- Verify deduplication logic is working
- Check date format in Sheets matches workflow format
- Ensure "Status" column is being checked correctly

### Slack Notifications Not Sending
- Verify Slack bot token has correct permissions
- Check channel names exist in workspace
- Review "Slack Error Fallback" for error details

## Maintenance

### Regular Updates
- Review baseline thresholds monthly
- Update clinic/specialty slugs if website structure changes
- Adjust priority rules based on business needs

### Performance Optimization
- Monitor execution time
- Consider pagination for large datasets
- Optimize regex patterns if needed

## Support

For issues or questions:
1. Check n8n execution logs
2. Review Google Sheets error log
3. Check Slack error notifications
4. Verify all credentials are valid

## License

This workflow is provided as-is for use in your dental practice SEO automation.

