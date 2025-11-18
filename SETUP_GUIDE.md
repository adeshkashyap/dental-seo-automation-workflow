# Quick Setup Guide

## Step-by-Step Implementation

### 1. Prepare Google Sheets

Create a new Google Sheet with:

**Sheet 1: "Tasks"**
```
A1: URL
B1: Location
C1: Specialty
D1: Issue
E1: Fix Recommendation
F1: Priority
G1: Assignee
H1: Notes
I1: Last Updated
J1: Created At
K1: Status
```

**Sheet 2: "Error Log"**
```
A1: Timestamp
B1: Error
C1: Retry Count
D1: Handled
```

Copy the Sheet ID from the URL (the long string between `/d/` and `/edit`)

### 2. Set Up Slack Channels

Create these channels in your Slack workspace:
- `#seo-emergency`
- `#seo-implants`
- `#seo-pediatric`
- `#seo-cosmetic`
- `#seo-invisalign`
- `#seo-alerts`

### 3. Configure n8n Credentials

#### Google OAuth2 (for GSC, GA4, Sheets)
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable APIs:
   - Search Console API
   - Google Analytics Data API
   - Google Sheets API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URI: `https://your-n8n-instance.com/rest/oauth2-credential/callback`
6. Copy Client ID and Client Secret to n8n

#### SEMrush API
1. Log into SEMrush account
2. Go to API settings
3. Copy API key
4. Configure in n8n HTTP Request node

#### Slack
1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Create new app
3. Add Bot Token Scopes: `chat:write`
4. Install to workspace
5. Copy Bot User OAuth Token to n8n

### 4. Import Workflow

1. Open n8n
2. Click **Workflows** → **Import from File**
3. Select `dental-seo-automation-workflow.json`
4. Configure credentials for each node:
   - GSC nodes → Google OAuth2
   - GA4 node → Google OAuth2
   - Sheets nodes → Google OAuth2
   - SEMrush node → API Key
   - Slack nodes → Access Token

### 5. Set Environment Variables

In n8n settings, add:
```
GSC_SITE_URL=https://yourdomain.com
GA4_PROPERTY_ID=your-property-id
SEMRUSH_API_URL=https://api.semrush.com
SEMRUSH_PROJECT_ID=your-project-id
GOOGLE_SHEETS_TASK_PIPELINE_ID=your-sheet-id
```

### 6. Customize Clinic & Specialty Data

Edit the **"Initialize Constants"** node:

```javascript
const CLINICS = [
  { name: 'Downtown', slug: 'downtown' },
  { name: 'Northside', slug: 'northside' },
  { name: 'Southside', slug: 'southside' },
  { name: 'Eastside', slug: 'eastside' },
  { name: 'Westside', slug: 'westside' }
];

const SPECIALTIES = [
  { name: 'Emergency', slug: 'emergency' },
  { name: 'Implants', slug: 'implants' },
  { name: 'Pediatric', slug: 'pediatric' },
  { name: 'Cosmetic', slug: 'cosmetic' },
  { name: 'Invisalign', slug: 'invisalign' }
];
```

Update slugs to match your WordPress taxonomy slugs.

### 7. Adjust Baseline Thresholds

Edit the **"SEO Analysis"** node:

```javascript
const BASELINE_CTR = 0.05; // Your average CTR (5% = 0.05)
const BASELINE_CONVERSION = 10; // Your average daily conversions
```

### 8. Test the Workflow

1. Click **Execute Workflow** button
2. Check execution log for errors
3. Verify data appears in Google Sheets
4. Check Slack for notifications

### 9. Activate Schedule

1. Click on **"Daily Schedule Trigger"** node
2. Verify schedule is set to 24 hours
3. Click **Active** toggle to enable

## Troubleshooting

### "Authentication failed" errors
- Re-authenticate OAuth2 credentials
- Check API permissions in Google Cloud Console
- Verify redirect URI matches n8n instance

### "No data returned" from APIs
- Check date ranges (workflow uses last 24 hours)
- Verify property/site URLs are correct
- Check API quotas haven't been exceeded

### Tasks not appearing in Sheets
- Verify Sheet ID is correct
- Check sheet names match exactly ("Tasks", "Error Log")
- Ensure OAuth2 has write permissions

### Slack notifications not sending
- Verify bot is added to channels
- Check bot token has `chat:write` scope
- Test channel names are correct (case-sensitive)

### Duplicate tasks appearing
- Check date format in Sheets matches workflow format
- Verify "Status" column is being read correctly
- Ensure deduplication window (14 days) is appropriate

## Maintenance Checklist

**Weekly:**
- Review task pipeline in Google Sheets
- Check error log for recurring issues
- Verify all notifications are being received

**Monthly:**
- Review and adjust baseline thresholds
- Update clinic/specialty slugs if website changes
- Review priority rules and routing logic
- Check API quota usage

**Quarterly:**
- Audit workflow performance
- Review and optimize SEO analysis logic
- Update error handling if new error types appear

## Support Resources

- n8n Documentation: https://docs.n8n.io
- Google Search Console API: https://developers.google.com/webmaster-tools
- GA4 API: https://developers.google.com/analytics/devguides/reporting/data/v1
- SEMrush API: https://developer.semrush.com

