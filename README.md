# Tenable Audit Log Review

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-blue)](https://claude.ai/code)
[![Tenable](https://img.shields.io/badge/Tenable-Vulnerability%20Management-red)](https://www.tenable.com/)

> **Daily audit log analyzer for Tenable Vulnerability Management and Tenable One that identifies security-relevant activities, anomalies, and operational patterns.**

## 🎯 Overview

The **Tenable Audit Log Review** skill is an AI-powered security audit analyzer designed for daily review of Tenable audit logs. It automatically categorizes user activities, detects anomalies, assesses behavioral patterns, and generates comprehensive reports with actionable recommendations.

This skill helps security teams:
- 🔍 **Detect anomalies** - Identify suspicious patterns, privilege escalations, and unauthorized access
- 📊 **Monitor user behavior** - Track authentication, configuration changes, and data access
- 🚨 **Alert on risks** - Flag aggressive or suspicious activity with severity classification
- 📈 **Ensure compliance** - Generate audit trails for SOC 2, ISO 27001, PCI DSS, HIPAA
- 💡 **Provide insights** - Actionable recommendations prioritized by impact

### Key Features

✅ **8 Activity Categories** - Authentication, User Management, Scans, Configuration, Data Access, Assets, API, Deletions  
✅ **4-Tier Classification** - Normal, Elevated, Aggressive, Suspicious  
✅ **Anomaly Detection** - Temporal, behavioral, sequence, volume, geographic patterns  
✅ **Dual Authentication** - Tenable MCP Server or Direct API  
✅ **Multiple Output Formats** - Markdown, HTML, JSON (for SIEM integration)  
✅ **Compliance Ready** - SOC 2, ISO 27001, PCI DSS, HIPAA audit trail highlights  
✅ **Baseline Learning** - Establishes behavioral baselines for future anomaly detection

---

## 📋 Table of Contents

- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Usage Examples](#-usage-examples)
- [Output Formats](#-output-formats)
- [Classification System](#-classification-system)
- [Anomaly Detection](#-anomaly-detection)
- [Configuration](#-configuration)
- [Integration](#-integration)
- [Examples](#-examples)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Installation

### Prerequisites

- **Claude Code** - CLI, desktop app, or web at claude.ai/code
- **Tenable access** - Tenable VM or Tenable One, reachable via the Tenable MCP Server or Tenable API keys (Administrator role is required for audit log access). See [Configuration](#-configuration) for how to set these up.

### Install the skill

Claude Code skills are installed by copying the skill directory into `~/.claude/skills/<skill-name>/` so that `~/.claude/skills/<skill-name>/SKILL.md` exists:

```bash
# 1. Clone this repository
git clone https://github.com/dpickenstenable/tenable-audit-log-review-agent.git

# 2. Copy the skill so that ~/.claude/skills/tenable-audit-log-review/SKILL.md exists
mkdir -p ~/.claude/skills/tenable-audit-log-review
cp -r tenable-audit-log-review-agent/tenable-audit-log-review/* ~/.claude/skills/tenable-audit-log-review/

# 3. Verify
ls ~/.claude/skills/tenable-audit-log-review/SKILL.md
```

Restart Claude Code (or start a new session) so it picks up the new skill.

For authentication and integration setup, see the [Configuration](#-configuration) section below.

### How to Use

**You interact with this skill using natural language in Claude Code** - no coding required!

Open Claude Code and simply say:
```
/tenable-audit-log-review
```

The skill will analyze the last 24 hours of Tenable audit logs and generate a security summary.

**Behind the scenes**, Claude Code invokes the skill. You don't need to write any code or technical commands - just describe what you want in plain English.

---

## 📖 Usage Examples

### Daily Review (Default)

```
Run the daily audit log review
```

Analyzes the last 24 hours of audit activity.

### Custom Time Range

```
Audit log review for last week
```

```
Audit log review for June 1-15, 2026
```

### User-Specific Investigation

```
Audit log review for dpickens@sandbox.io in last 48 hours
```

### Post-Incident Analysis

```
Audit log review for June 20, 2026, focus on after-hours activity
```

### Generate HTML Report

```
Run audit log review and generate HTML dashboard
```

### Export for SIEM

```
Run audit log review and export JSON for SIEM integration
```

---

## 📊 Output Formats

### 1. Markdown Report (Default)

Clean, readable text report with:
- Executive summary
- Activity breakdown by category
- User behavioral analysis
- Anomalies & alerts
- Compliance highlights
- Actionable recommendations

**Output:** `Tenable-Audit-Log-Review-YYYY-MM-DD.md`

### 2. HTML Dashboard

Interactive web dashboard with:
- Overview cards (total events, users, alerts)
- Color-coded classification badges
- Structured tables and timelines
- Print-to-PDF button
- Professional styling

**Output:** `Tenable-Audit-Log-Review-YYYY-MM-DD.html`

**To generate PDF:** Open HTML in browser, click "Print to PDF" button or press Cmd+P → Save as PDF

### 3. JSON Export (SIEM/Integration)

Machine-readable JSON for integration with:
- SIEM platforms (Splunk, Sentinel, QRadar)
- Ticketing systems (Jira, ServiceNow)
- Custom dashboards
- Automation workflows

**Output:** `Tenable-Audit-Log-Review-YYYY-MM-DD.json`

---

## 🎨 Classification System

The skill uses a **4-tier classification system** to assess user activity:

### 🟢 NORMAL - Expected, routine activity
- Regular business hours usage
- Actions consistent with user role
- Moderate volume of activity
- No suspicious patterns

### 🟡 ELEVATED - Higher-than-usual but legitimate
- Heavy usage (deep analysis, incident response)
- Administrative actions (configuration, user management)
- Off-hours activity with business justification
- Bulk operations (mass scan launch, report generation)

### 🟠 AGGRESSIVE - High-impact activity requiring review
- High-frequency actions (potential automation gone wrong)
- Bulk deletions or modifications
- Privilege changes
- After-hours + high-impact actions combined

### 🔴 SUSPICIOUS - Potential security incident
- Anomalous sequences (attack chain patterns)
- Unauthorized privilege escalation
- Data exfiltration indicators (bulk export by unusual user)
- Cover-up patterns (delete after access)
- Failed auth attempts followed by unusual activity
- Impossible travel or IP anomalies

---

## 🔍 Anomaly Detection

The skill employs **six anomaly detection heuristics**:

### 1. Temporal Anomalies
- After-hours activity (outside 6 AM - 8 PM local time)
- Weekend activity in Monday-Friday organizations
- Sudden spikes in activity volume

### 2. User Behavior Anomalies
- User performing actions outside their normal role
- First-time actions (user's first scan launch, first export)
- Deviation from user's historical pattern

### 3. Sequence Anomalies
- Login → privilege escalation → sensitive action → logout (attack chain)
- Scan launch → export → deletion (reconnaissance + cover-up)
- User creation → data access → user deletion (temporary access abuse)

### 4. Volume Anomalies
- Sudden increase in API calls (10x normal)
- Bulk operations (>20 similar actions in short window)
- Repeated failed attempts followed by success (brute force)

### 5. Geographic Anomalies
- Logins from unusual countries/regions
- Impossible travel (two distant locations within implausible timeframe)

### 6. Correlation Anomalies
- Activity correlated with external events (breach disclosure, employee termination)
- Multiple users performing same unusual action (coordinated?)

---

## ⚙️ Configuration

### Tenable MCP Server (Recommended)

Configure the [Tenable MCP Server](https://github.com/tenable/mcp-server-tenable) for seamless authentication:

1. Install Tenable MCP Server
2. Configure with your Tenable API keys
3. The skill will automatically detect and use MCP

**Benefits:**
- ✅ Automatic authentication handling
- ✅ Rate limiting protection
- ✅ Error handling and retries
- ✅ Session management

### Direct API Configuration

Set environment variables:

```bash
# macOS/Linux
export TENABLE_ACCESS_KEY="your_access_key_here"
export TENABLE_SECRET_KEY="your_secret_key_here"

# Windows PowerShell
$env:TENABLE_ACCESS_KEY="your_access_key_here"
$env:TENABLE_SECRET_KEY="your_secret_key_here"
```

Or configure in Claude Code settings:

```json
{
  "env": {
    "TENABLE_ACCESS_KEY": "your_access_key_here",
    "TENABLE_SECRET_KEY": "your_secret_key_here"
  }
}
```

### Generating Tenable API Keys

1. Log into Tenable (cloud.tenable.com or your on-prem instance)
2. Navigate to **Settings** → **My Account** → **API Keys**
3. Click **Generate** → Copy Access Key and Secret Key
4. **Required Permissions:** Administrator role (for audit log access)

---

## 🔗 Integration

### Daily Scheduled Review (Recommended)

**Using Cron (macOS/Linux):**

```bash
# Edit crontab
crontab -e

# Add daily 8 AM review
0 8 * * * /usr/local/bin/claude "/tenable-audit-log-review Run daily audit log review"
```

**Using GitHub Actions:**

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

### SIEM Integration

**Export to Splunk:**

```bash
# Generate JSON export
claude "/tenable-audit-log-review Run audit log review and export JSON"

# Send to Splunk
curl -k https://splunk:8088/services/collector \
  -H "Authorization: Splunk YOUR_HEC_TOKEN" \
  -d @Tenable-Audit-Log-Review-$(date +%Y-%m-%d).json
```

**Export to Azure Sentinel:**

```bash
# Use Azure Log Analytics API
az monitor log-analytics workspace table create \
  --resource-group myResourceGroup \
  --workspace-name myWorkspace \
  --name TenableAuditLogs_CL \
  --columns @Tenable-Audit-Log-Review-$(date +%Y-%m-%d).json
```

### Slack Notifications

Configure alerts for critical findings:

```bash
# In your automation script
if grep -q "🔴 CRITICAL" Tenable-Audit-Log-Review-*.md; then
  curl -X POST -H 'Content-type: application/json' \
    --data '{"text":"🚨 Critical findings in today'\''s Tenable audit log review!"}' \
    YOUR_SLACK_WEBHOOK_URL
fi
```

---

## 📚 Examples

### Example 1: Daily Security Operations

```bash
#!/bin/bash
# daily-tenable-review.sh

# Run audit log review
claude "/tenable-audit-log-review Run daily audit log review"

# Generate PDF report
open Tenable-Audit-Log-Review-$(date +%Y-%m-%d).html
# Then print to PDF manually, or use:
# /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
#   --headless --disable-gpu --print-to-pdf=report.pdf \
#   Tenable-Audit-Log-Review-$(date +%Y-%m-%d).html

# Email to security team
mail -s "Daily Tenable Audit Log Review" security@company.com < Tenable-Audit-Log-Review-$(date +%Y-%m-%d).md
```

### Example 2: Incident Investigation

```
Audit log review for dpickens@sandbox.io from June 15-20, 2026
Focus on after-hours activity and data exports
Generate detailed timeline
```

### Example 3: Compliance Audit

```
Run audit log review for Q2 2026 (April 1 - June 30)
Include full compliance highlights for SOC 2 audit
Export JSON for evidence archive
```

### Example 4: Weekly Executive Summary

```
Run audit log review for last 7 days
Generate HTML dashboard
Include week-over-week trend comparison
Highlight top 3 security concerns
```

---

## 🐛 Troubleshooting

### Skill Not Found

**Error:** `Skill 'tenable-audit-log-review' not found`

**Solution:** The skill file may not be properly named or located. Verify:

```bash
# Check skill file exists
ls -la ~/.claude/skills/tenable-audit-log-review/SKILL.md

# Check frontmatter name field matches
head -10 ~/.claude/skills/tenable-audit-log-review/SKILL.md
```

The `name:` field in frontmatter should be `tenable-audit-log-review`.

### API Authentication Failure

**Error:** `Unable to retrieve audit logs from Tenable API. Error: 401 Unauthorized`

**Solution:**

1. Verify API keys are correct:
   ```bash
   echo $TENABLE_ACCESS_KEY
   echo $TENABLE_SECRET_KEY
   ```

2. Check user has Administrator role in Tenable (required for audit log access)

3. Test API access manually:
   ```bash
   curl -H "X-ApiKeys: accessKey=$TENABLE_ACCESS_KEY; secretKey=$TENABLE_SECRET_KEY" \
     https://cloud.tenable.com/audit-log/v1/events?limit=1
   ```

### No Events Found

**Error:** `No events found in specified time window`

**Solution:**

- Expand time window (audit logs may have been quiet)
- Verify Tenable audit log retention settings
- Check if audit logging is enabled in your Tenable instance

### MCP Server Not Found

**Error:** `Tenable MCP Server not available`

**Solution:**

1. Install Tenable MCP Server: [github.com/tenable/mcp-server-tenable](https://github.com/tenable/mcp-server-tenable)
2. Configure MCP in Claude Code settings
3. Or fall back to direct API authentication (set environment variables)

### Rate Limit Exceeded

**Error:** `429 Too Many Requests`

**Solution:**

- Reduce query frequency (space out audit log reviews)
- Use Tenable MCP Server (handles rate limiting automatically)
- Increase delay between API calls in skill configuration

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

### Reporting Issues

- Check existing issues before creating a new one
- Provide detailed reproduction steps
- Include skill version, Claude Code version, Tenable instance type

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test thoroughly with real Tenable audit logs
5. Commit with clear messages (`git commit -m 'Add amazing feature'`)
6. Push to branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/tenable-audit-log-review-agent.git
cd tenable-audit-log-review-agent

# Create test environment
mkdir -p ~/.claude/skills/tenable-audit-log-review
cp -R tenable-audit-log-review/* ~/.claude/skills/tenable-audit-log-review/

# Test the skill
# In Claude Code: "/tenable-audit-log-review"
```

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Tenable, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

- **Claude Code** by Anthropic - AI-powered development environment
- **Tenable** - Vulnerability Management and Exposure Management platform
- **Tenable MCP Server** - Model Context Protocol integration for Tenable API

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/dpickenstenable/tenable-audit-log-review-agent/issues)
- **Tenable Support:** [Tenable Community](https://community.tenable.com/)
- **Claude Code:** [claude.ai/code](https://claude.ai/code)

---

## 🗺️ Roadmap

- [ ] Real-time alerting integration (webhook support)
- [ ] Machine learning-based anomaly scoring
- [ ] Multi-tenant support (analyze multiple Tenable instances)
- [ ] Historical baseline comparison (week-over-week, month-over-month)
- [ ] Integration with Tenable Security Center (on-prem)
- [ ] Custom rule engine for organization-specific policies
- [ ] Automated remediation suggestions with runbooks

---

## 🔗 Related Projects

- [Tenable MCP Server](https://github.com/tenable/mcp-server-tenable) - Model Context Protocol server for Tenable API
- [Tenable Health Check Agent](https://github.com/d-zito/tenable-healthcheck-agent) - Infrastructure health monitoring
- [Tenable ServiceNow Sync](https://github.com/dpickenstenable/tenable-servicenow-sync) - Sync Tenable findings to ServiceNow

---

**Made with ❤️ for the security community**

If this skill helps your security operations, please ⭐ star the repository!
