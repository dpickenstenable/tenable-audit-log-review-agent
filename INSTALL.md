# Installation & Usage Guide

This guide explains how to install and invoke the Tenable Audit Log Review skill in Claude Code.

## What You Need

1. **Claude Code** - The CLI, desktop app, or web interface at claude.ai/code
2. **Tenable VM or Tenable One** - Active instance
3. **API Access** - Either Tenable MCP Server OR Tenable API keys
4. **Permissions** - Administrator role in Tenable (required for audit log access)

## What This Skill Does

The Tenable Audit Log Review skill is your AI-powered security audit analyst. It automatically reviews Tenable audit logs daily to identify security-relevant activities, detect anomalies, and assess behavioral patterns.

**Think of it as having a SOC analyst review your Tenable logs every day:**
- **Authentication monitoring** - Who logged in, from where, when
- **User behavior analysis** - Normal vs. suspicious activity patterns
- **Configuration tracking** - What changed, who changed it
- **Data access monitoring** - Exports, API usage, bulk queries
- **Anomaly detection** - After-hours activity, privilege escalations, unusual sequences
- **Compliance evidence** - Audit trail for SOC 2, ISO 27001, PCI DSS, HIPAA

**What you get:**
- Daily summary report with activity breakdown
- User behavioral classification (Normal, Elevated, Aggressive, Suspicious)
- Actionable alerts for concerning patterns
- Compliance highlights for audit evidence
- Multiple output formats (Markdown, HTML, JSON)

## Installation

### Option 1: Install from Repository (Recommended)

```bash
# Clone the repository
git clone https://github.com/dpickenstenable/tenable-audit-log-review-agent.git

# Copy the skill directory contents
mkdir -p ~/.claude/skills/tenable-audit-log-review
cp -R tenable-audit-log-review-agent/tenable-audit-log-review/* ~/.claude/skills/tenable-audit-log-review/

# Verify installation
ls -la ~/.claude/skills/tenable-audit-log-review/SKILL.md
```

### Option 2: Manual Installation

1. Download the `SKILL.md` file from the `tenable-audit-log-review/` directory in this repository
2. Save it to your Claude Code skills directory:
   - **macOS/Linux:** `~/.claude/skills/tenable-audit-log-review/SKILL.md`
   - **Windows:** `%USERPROFILE%\.claude\skills\tenable-audit-log-review\SKILL.md`

## Pre-Installation Setup

### Step 1: Verify Administrator Access

Audit log access requires Administrator role in Tenable.

**Check your role:**
1. Log into Tenable (cloud.tenable.com or your on-prem URL)
2. Navigate to **Settings → My Account**
3. Under **Role**, verify you have **Administrator**

**If you don't have Administrator:**
- Ask your Tenable administrator to grant it
- Or ask them to generate audit log reports for you
- Without Administrator, you cannot access audit logs via API

### Step 2: Set Up Authentication

Choose one of two authentication methods:

#### Method A: Tenable MCP Server (Recommended)

If you have the Tenable MCP Server configured, the skill will automatically use it.

**Benefits:**
- Automatic authentication
- Rate limiting protection
- No credential management needed

**Setup:** Follow the [Tenable MCP Server installation guide](https://github.com/tenable/mcp-server-tenable)

#### Method B: Direct API Authentication

If MCP is unavailable, set environment variables:

```bash
# macOS/Linux
export TENABLE_ACCESS_KEY="your_access_key_here"
export TENABLE_SECRET_KEY="your_secret_key_here"

# Windows PowerShell
$env:TENABLE_ACCESS_KEY="your_access_key_here"
$env:TENABLE_SECRET_KEY="your_secret_key_here"
```

**Generating API Keys:**
1. Log into Tenable
2. Navigate to **Settings → My Account → API Keys**
3. Click **Generate**
4. Copy both Access Key and Secret Key
5. **Required Permissions:** Administrator role

## How to Invoke the Skill

The skill runs inside Claude Code conversations. You interact with it using natural language.

### Step 1: Start Claude Code

Open Claude Code in your preferred interface:
- **CLI:** Run `claude` in your terminal
- **Desktop:** Launch the Claude Code app
- **Web:** Visit claude.ai/code

### Step 2: Invoke the Skill with Natural Language

In the Claude Code conversation, simply type:

```
/tenable-audit-log-review
```

Or be more specific:

```
Use the Tenable Audit Log Review skill to analyze the last 24 hours
of activity and flag any suspicious patterns
```

**Behind the scenes**, Claude Code will invoke the skill. You don't need to write any JavaScript or technical commands.

### Using Opus Model for More Thorough Analysis

By default, skills run with the Sonnet model. For more comprehensive, thorough analysis, you can upgrade to the **Opus model with high effort**.

**When to use Opus:**
- Compliance audits, security investigations, quarterly access reviews, detecting anomalous behavior patterns
- Need deeper analysis and more detailed recommendations
- Want exhaustive reports with step-by-step details
- Preparing for audits requiring comprehensive documentation
- First-time analysis of a new environment

**How to use Opus:**

In your Claude Code conversation, specify the model before invoking the skill:

```
Switch to Opus model

Then run the Tenable Audit Log Review with comprehensive anomaly detection
```

**Or use the direct command:**

```
/model opus

Run the Tenable Audit Log Review with comprehensive anomaly detection
```

**What changes with Opus + high effort:**
- ✅ More detailed analysis for each finding
- ✅ Deeper context about why issues matter
- ✅ More comprehensive recommendations
- ✅ Additional cross-references between related items
- ✅ More thorough validation steps
- ✅ Longer, more detailed reports (expect 2-3x length)

**Trade-offs:**
- ⏱️ Takes longer to complete (2-5x slower than Sonnet)
- 💰 Uses more tokens (higher cost)
- 📄 Generates longer reports (more to read)

**Recommendation:** Start with Sonnet for routine analysis, use Opus for quarterly deep-dives or audit preparation.

### What Happens Next

1. **Skill starts** - Claude Code invokes the Tenable Audit Log Review skill
2. **Time window determination** - Defaults to last 24 hours
3. **Log retrieval** - The skill queries Tenable audit log API
4. **Activity categorization** - Groups events into 8 categories
5. **Pattern analysis** - Detects anomalies and behavioral patterns
6. **User classification** - Assigns behavioral labels (Normal, Elevated, Aggressive, Suspicious)
7. **Report generation** - Creates comprehensive summary with alerts
8. **Output** - Presents report in requested format (console, HTML, JSON)

## Complete Example Walkthrough

### Scenario: Daily morning security review

**Your situation:**
- Security team reviews Tenable logs daily
- Need to catch suspicious activity early
- Want automated analysis instead of manual review
- Looking for after-hours activity, privilege escalations, bulk exports

**Step 1: Start Claude Code**
```bash
claude
```

**Step 2: Invoke the skill**
```
/tenable-audit-log-review
```

**Step 3: The skill analyzes last 24 hours**
```
Tenable Audit Log Review - Analyzing last 24 hours...

Analysis Period: June 23, 2026 00:00 UTC - June 24, 2026 00:00 UTC

✓ Retrieved 347 audit log events
✓ Identified 5 unique users
✓ Categorized into 8 activity types
✓ Detected 2 patterns requiring attention

Analysis complete!
```

**Step 4: Review executive summary**

```
EXECUTIVE SUMMARY

Activity Level: Moderate (347 events, 5 users)

Overall Assessment: Mostly normal operations with one elevated activity pattern.
User 'dpickens@sandbox.io' conducted heavy vulnerability analysis session
from 7-8 PM (156 actions). Activity consistent with incident investigation
based on off-hours timing and focused vulnerability searches.

Key Highlights:
- No failed authentication attempts (good security posture)
- No privilege escalations or user management changes
- One after-hours analysis session (flagged as Elevated, not Suspicious)
- Asset age-out policy removed 45 assets (TTL policy: 180 days, normal rate)
- API usage: Moderate, primarily from Hexa MCP integration

Security Posture: GOOD - No critical concerns identified
```

**Step 5: Review activity breakdown**

```
ACTIVITY BY CATEGORY

A. Authentication & Access - 3 events
   ✓ 3 user logins (business hours, known IPs)
   ✓ 0 failed authentication attempts
   Assessment: 🟢 Normal

B. Scan Activity - 12 events
   ✓ 8 scheduled scans launched
   ✓ 4 scans completed
   Assessment: 🟢 Normal

C. Data Access & Exports - 156 events
   ⚠️ Heavy vulnerability searches by dpickens@sandbox.io (7-8 PM)
   ✓ No bulk exports detected
   Assessment: 🟡 Elevated (after-hours, high volume)

[... more categories ...]
```

**Step 6: Review user behavioral classification**

```
USER ACTIVITY SUMMARY

| User | Logins | Actions | Top Activity | Classification | Notes |
|------|--------|---------|--------------|----------------|-------|
| dpickens@sandbox.io | 2 | 156 | Vulnerability searches | 🟡 Elevated | After-hours analysis session 7-8 PM |
| dg@sandbox.io | 0 | 1 | Session timeout | 🟢 Normal | Inactive |
| Hexa MCP | 1 | 15 | API inventory queries | 🟢 Normal | AI-powered analysis |
| scanner-service | 0 | 12 | Automated scans | 🟢 Normal | Scheduled jobs |
```

**Step 7: Review anomalies & alerts**

```
ANOMALIES & ALERTS

🟡 WARNING - Review Recommended

[19:45 UTC] - dpickens@sandbox.io - Heavy vulnerability searches (156 queries in 1 hour)
- Why flagged: After-hours + high volume
- Context: Appears to be incident investigation or deep analysis
- Recommended action: Verify business justification with user

ℹ️ INFO - Informational

[Multiple times] - Asset age-out events (45 assets removed)
- Context: Automatic TTL policy (180 days), rate: 1.9 assets/hour (normal)
- No action needed
```

**Step 8: Access the report**

The skill generates:
- Console output (shown above)
- `Tenable-Audit-Log-Review-2026-06-23.md` - Markdown report
- Optional: `Tenable-Audit-Log-Review-2026-06-23.html` - Interactive dashboard
- Optional: `Tenable-Audit-Log-Review-2026-06-23.json` - SIEM-ready JSON

## Advanced Usage Examples

### Example 1: Custom Time Range

```
Run audit log review for the last 7 days
```

The skill will:
- Query June 17-23, 2026 (7 days)
- Show week-over-week trends
- Identify patterns across the full week
- Provide day-by-day breakdown

### Example 2: User-Specific Investigation

```
Audit log review for dpickens@sandbox.io over the last 48 hours.
Focus on what they accessed and changed.
```

The skill will:
- Filter to specific user only
- Create detailed timeline of all actions
- Analyze behavioral patterns
- Flag any deviations from normal activity

### Example 3: Post-Incident Analysis

```
Run audit log review for June 20, 2026. Focus on after-hours activity
and any configuration changes or data exports.
```

The skill will:
- Analyze specific date
- Filter to non-business hours (8 PM - 6 AM)
- Highlight configuration changes and exports
- Flag suspicious sequences (e.g., login → export → deletion)

### Example 4: Generate HTML Dashboard

```
Run daily audit log review and generate an HTML dashboard for our
security team meeting
```

The skill will:
- Perform standard analysis
- Generate interactive HTML report
- Include charts and visualizations
- Add "Print to PDF" button for archiving

### Example 5: Export for SIEM

```
Run audit log review and export JSON format for ingestion into Splunk
```

The skill will:
- Perform analysis
- Generate structured JSON output
- Format for SIEM compatibility
- Include all alerts and classifications

### Example 6: Focus on Failed Logins

```
Audit log review for last week. Flag any failed authentication attempts
or repeated login failures.
```

The skill will:
- Filter authentication events
- Identify failed attempts
- Check for brute force patterns (repeated failures then success)
- Report potential credential attacks

### Example 7: Compliance Audit Preparation

```
Run audit log review for Q2 2026 (April 1 - June 30). Include full
compliance highlights for SOC 2 audit.
```

The skill will:
- Analyze 3-month period
- Summarize user provisioning events
- Track configuration changes
- Document data access patterns
- Generate compliance-ready report

### Example 8: Monitor Privileged Users

```
Daily audit log review with focus on Administrator accounts.
Flag any privilege escalations or sensitive configuration changes.
```

The skill will:
- Filter to Administrator role users
- Highlight user management actions
- Flag permission changes
- Report policy modifications

### Example 9: Track API Usage

```
Audit log review for last 24 hours. Show me all API activity and
identify any unusual patterns or rate limit hits.
```

The skill will:
- Filter to API-related events
- Show endpoint usage patterns
- Identify high-frequency calls
- Flag rate limit issues

### Example 10: Weekly Executive Summary

```
Run audit log review for last 7 days. Generate HTML dashboard with
week-over-week comparison and top 3 security concerns for leadership.
```

The skill will:
- Analyze full week
- Compare to previous week
- Highlight trend changes
- Format for executive presentation
- Focus on business impact

## Understanding the Output

### Activity Categories

**A. Authentication & Access**
- Logins, logouts, session events
- Failed authentication attempts
- API key usage
- Geographic/IP anomalies

**B. User & Permission Management**
- User account creation/deletion
- Role/permission changes
- Privilege escalations
- Service account activity

**C. Scan Activity**
- Scan launches, stops, deletions
- Schedule modifications
- High-frequency scan patterns
- Unusual target networks

**D. Configuration Changes**
- Policy modifications
- Scanner reconfigurations
- Agent updates
- Global settings changes

**E. Data Access & Exports**
- Vulnerability data exports
- Report generation
- API-driven data access
- Workbench queries

**F. Asset & Tag Management**
- Asset lifecycle events
- Tag creation/deletion
- Automatic age-out
- Manual asset deletions

**G. API & Integration Activity**
- API endpoint usage
- Integration activity (MCP, custom scripts)
- Rate patterns
- Authentication methods

**H. Deletion & Cleanup Events**
- Resource deletions (scans, policies, users)
- Timing and patterns
- Evidence destruction indicators

### Behavioral Classifications

**🟢 NORMAL** - Expected, routine activity
- Business hours usage
- Actions consistent with user role
- Moderate volume
- No suspicious patterns

**🟡 ELEVATED** - Higher than usual but legitimate
- Heavy usage (incident response, deep analysis)
- Administrative actions
- Off-hours with business justification
- Bulk operations

**🟠 AGGRESSIVE** - High-impact requiring review
- High-frequency actions
- Bulk deletions/modifications
- Privilege changes
- After-hours + high-impact combined

**🔴 SUSPICIOUS** - Potential security incident
- Anomalous sequences (attack chains)
- Unauthorized privilege escalation
- Data exfiltration indicators
- Cover-up patterns (delete after access)
- Failed auth then unusual activity
- Impossible travel

### Anomaly Detection Heuristics

**1. Temporal Anomalies**
- After-hours activity (outside 6 AM - 8 PM)
- Weekend activity in weekday organizations
- Sudden spikes in volume

**2. User Behavior Anomalies**
- Actions outside normal role
- First-time actions
- Deviation from historical pattern

**3. Sequence Anomalies**
- Login → privilege escalation → sensitive action → logout
- Scan → export → deletion
- User creation → data access → user deletion

**4. Volume Anomalies**
- Sudden 10x increase in API calls
- Bulk operations (>20 similar actions)
- Repeated failures then success

**5. Geographic Anomalies**
- Logins from unusual countries
- Impossible travel (distant locations quickly)

**6. Correlation Anomalies**
- Activity correlated with external events
- Multiple users, same unusual action

## Troubleshooting

### Issue: "Skill not found"

**Problem:** The skill isn't installed correctly.

**Solution:**
```bash
# Verify file exists
ls -la ~/.claude/skills/tenable-audit-log-review/SKILL.md

# Check frontmatter name field
head -10 ~/.claude/skills/tenable-audit-log-review/SKILL.md

# Reinstall if needed
git clone https://github.com/dpickenstenable/tenable-audit-log-review-agent.git
mkdir -p ~/.claude/skills/tenable-audit-log-review
cp -R tenable-audit-log-review-agent/tenable-audit-log-review/* ~/.claude/skills/tenable-audit-log-review/
```

### Issue: "API authentication failed - 401 Unauthorized"

**Problem:** Invalid API keys or insufficient permissions.

**Solution:**
```bash
# Verify environment variables
echo $TENABLE_ACCESS_KEY
echo $TENABLE_SECRET_KEY

# Test API access manually
curl -H "X-ApiKeys: accessKey=$TENABLE_ACCESS_KEY; secretKey=$TENABLE_SECRET_KEY" \
  https://cloud.tenable.com/audit-log/v1/events?limit=1

# Check user role in Tenable (must be Administrator)
```

### Issue: "No events found in specified time window"

**Problem:** No audit log activity or time window too narrow.

**Solution:**
- Expand time window: "Audit log review for last 7 days"
- Verify audit logging is enabled in Tenable
- Check audit log retention settings
- Environment may genuinely be quiet (inactive period)

### Issue: "MCP Server not available"

**Problem:** Tenable MCP Server isn't running or configured.

**Solution:**
1. Install Tenable MCP Server: [github.com/tenable/mcp-server-tenable](https://github.com/tenable/mcp-server-tenable)
2. Configure MCP in Claude Code settings
3. Or use direct API authentication (set environment variables)

### Issue: "Rate limit exceeded - 429 Too Many Requests"

**Problem:** Too many API calls in short time.

**Solution:**
- Reduce query frequency
- Use MCP Server (handles rate limiting automatically)
- Wait for automatic retry with exponential backoff

### Issue: "HTML report not generating"

**Problem:** The skill may default to console/markdown output.

**Solution:**
Explicitly request HTML:
```
Run audit log review and generate HTML dashboard
```

## Security & Privacy

### Data Sensitivity

Audit logs contain:
- Usernames (PII)
- IP addresses
- Timestamps
- Actions performed

**Protect reports:**
- Store in secure locations (not public repos)
- Limit access to security team
- Redact data if sharing externally
- Follow data retention policies

### What the Skill Does NOT Access

The skill only reads audit logs. It does **NOT**:
- Access vulnerability data
- Read credentials or API keys
- Modify configurations
- Change user permissions
- Delete assets
- Alter scan settings

### API Key Security

**Best practices:**
- Use environment variables
- Rotate API keys quarterly
- Use MCP Server when possible
- Audit API key usage regularly

### Compliance Considerations

**Audit log review supports:**
- SOC 2 (access control evidence, monitoring)
- ISO 27001 (security event logging)
- PCI DSS (audit trail requirements)
- HIPAA (access to ePHI tracking)

**Archive reports for compliance:**
- Save monthly/quarterly reports
- Keep for required retention period
- Include in audit evidence packages

## Tips for Best Results

### DO:

✅ **Run daily** - Morning security review, catch issues early

✅ **Establish baselines** - First run establishes normal patterns

✅ **Investigate Elevated/Aggressive** - Don't ignore warnings

✅ **Document false positives** - Train the skill by providing context

✅ **Correlate with other logs** - Cross-reference with firewall, EDR

✅ **Schedule automated runs** - Use cron, GitHub Actions, or Claude Code scheduling

✅ **Export for SIEM** - Integrate with Splunk, Sentinel, etc.

✅ **Archive reports** - Keep for compliance and trend analysis

### DON'T:

❌ **Don't ignore 🔴 Suspicious alerts** - Investigate immediately

❌ **Don't run only after incidents** - Proactive monitoring prevents breaches

❌ **Don't forget business context** - Incident response creates elevated activity

❌ **Don't assume all anomalies are malicious** - Verify before escalating

❌ **Don't skip user feedback** - Tell the skill if activity was legitimate

❌ **Don't forget to adjust thresholds** - Tune for your environment

❌ **Don't try to run any code yourself** - Let Claude Code handle it

## Scheduling Daily Reviews

### Using Cron (macOS/Linux)

```bash
# Edit crontab
crontab -e

# Add daily 8 AM review
0 8 * * * /usr/local/bin/claude "/tenable-audit-log-review Run daily audit log review"
```

### Using GitHub Actions

```yaml
name: Daily Tenable Audit Review
on:
  schedule:
    - cron: '0 8 * * *'  # 8 AM daily
jobs:
  audit-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Audit Log Review
        env:
          TENABLE_ACCESS_KEY: ${{ secrets.TENABLE_ACCESS_KEY }}
          TENABLE_SECRET_KEY: ${{ secrets.TENABLE_SECRET_KEY }}
        run: |
          claude "/tenable-audit-log-review Run daily audit log review"
```

### Email Reports

```bash
#!/bin/bash
# daily-audit-review.sh

# Run review
claude "/tenable-audit-log-review Run daily audit log review"

# Email to security team
mail -s "Daily Tenable Audit Log Review" security@company.com < \
  Tenable-Audit-Log-Review-$(date +%Y-%m-%d).md
```

## Integration with SIEM

### Export to Splunk

```bash
# Generate JSON export
claude "/tenable-audit-log-review Run audit log review and export JSON"

# Send to Splunk HEC
curl -k https://splunk:8088/services/collector \
  -H "Authorization: Splunk YOUR_HEC_TOKEN" \
  -d @Tenable-Audit-Log-Review-$(date +%Y-%m-%d).json
```

### Export to Azure Sentinel

```bash
# Use Azure Log Analytics API
az monitor log-analytics workspace table create \
  --resource-group myResourceGroup \
  --workspace-name myWorkspace \
  --name TenableAuditLogs_CL \
  --columns @Tenable-Audit-Log-Review-$(date +%Y-%m-%d).json
```

### Slack Notifications

```bash
# Alert on critical findings
if grep -q "🔴 CRITICAL" Tenable-Audit-Log-Review-*.md; then
  curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"🚨 Critical findings in Tenable audit log review!"}' \
    YOUR_SLACK_WEBHOOK_URL
fi
```

## Next Steps After Running

1. **Review executive summary** - Get the big picture (1 minute)
2. **Check anomalies section** - Investigate any 🔴 or 🟠 alerts (5 minutes)
3. **Verify elevated activity** - Confirm 🟡 warnings have business justification (5 minutes)
4. **Archive the report** - Save for compliance and trend analysis
5. **Follow up on alerts** - Contact users if needed
6. **Adjust thresholds** - Tune the skill based on false positives
7. **Schedule next run** - Set up daily automation

## Getting Help

- **Issues:** [GitHub Issues](https://github.com/dpickenstenable/tenable-audit-log-review-agent/issues)
- **Documentation:** See README.md for comprehensive details
- **Tenable Support:** [Tenable Community](https://community.tenable.com/)
- **Claude Code:** [claude.ai/code](https://claude.ai/code)

---

**Ready to start?** Open Claude Code and say:

```
Run the daily audit log review
```

The skill will handle the rest!
