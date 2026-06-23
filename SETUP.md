# Tenable Audit Log Review Agent - Setup Guide

This guide walks you through setting up the Tenable Audit Log Review Agent from scratch, including all prerequisites and configuration options.

---

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Authentication Setup](#authentication-setup)
4. [First Run](#first-run)
5. [Automation Setup](#automation-setup)
6. [Output Configuration](#output-configuration)
7. [Troubleshooting](#troubleshooting)
8. [Advanced Configuration](#advanced-configuration)

---

## Prerequisites

### Required

✅ **Claude Code** - AI-powered development environment  
   - Install from: [claude.ai/code](https://claude.ai/code)
   - Minimum version: Latest stable release
   - Verify installation:
     ```bash
     claude --version
     ```

✅ **Tenable Account** - Vulnerability Management or Tenable One  
   - Tenable.io (cloud.tenable.com) OR
   - Tenable Security Center (on-prem)
   - Account must have **Administrator role** (required for audit log access)

✅ **API Access**  
   - Tenable API Keys (Access Key + Secret Key) OR
   - Tenable MCP Server configured

### Recommended

🟢 **Tenable MCP Server** - Simplifies authentication and rate limiting  
   - GitHub: [github.com/tenable/mcp-server-tenable](https://github.com/tenable/mcp-server-tenable)
   - Handles authentication, retries, and error handling automatically

🟢 **Git** - For version control and updates  
   ```bash
   git --version
   ```

---

## Installation

### Step 1: Download the Agent

**Option A: Clone from GitHub (Recommended)**

```bash
# Clone the repository
git clone https://github.com/dpickenstenable/tenable-audit-log-review-agent.git

# Navigate to directory
cd tenable-audit-log-review-agent
```

**Option B: Download ZIP**

1. Visit: [github.com/dpickenstenable/tenable-audit-log-review-agent](https://github.com/dpickenstenable/tenable-audit-log-review-agent)
2. Click **Code** → **Download ZIP**
3. Extract the ZIP file

### Step 2: Install the Agent

Copy the agent file to Claude Code's agents directory:

**macOS/Linux:**
```bash
# Create agents directory if it doesn't exist
mkdir -p ~/.claude/agents

# Copy agent file
cp agent.md ~/.claude/agents/tenable-audit-log-review.md

# Verify installation
ls -la ~/.claude/agents/tenable-audit-log-review.md
```

**Windows (PowerShell):**
```powershell
# Create agents directory if it doesn't exist
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\agents"

# Copy agent file
Copy-Item agent.md "$env:USERPROFILE\.claude\agents\tenable-audit-log-review.md"

# Verify installation
Get-Item "$env:USERPROFILE\.claude\agents\tenable-audit-log-review.md"
```

### Step 3: Verify Installation

Open Claude Code and check that the agent is available:

```
In Claude Code terminal:
> claude agents list
```

You should see `Tenable Audit Log Review` in the list.

---

## Authentication Setup

Choose one of two authentication methods:

### Method 1: Tenable MCP Server (Recommended)

The Tenable MCP Server provides seamless authentication and API management.

#### Install Tenable MCP Server

```bash
# Install via npm (if available)
npm install -g @tenable/mcp-server

# OR follow installation guide at:
# https://github.com/tenable/mcp-server-tenable
```

#### Configure MCP Server

1. Create MCP configuration file:

**macOS/Linux:**
```bash
mkdir -p ~/.config/tenable-mcp
nano ~/.config/tenable-mcp/config.json
```

**Windows:**
```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\tenable-mcp"
notepad "$env:APPDATA\tenable-mcp\config.json"
```

2. Add your Tenable API credentials:

```json
{
  "tenable": {
    "accessKey": "YOUR_ACCESS_KEY_HERE",
    "secretKey": "YOUR_SECRET_KEY_HERE",
    "url": "https://cloud.tenable.com"
  }
}
```

3. Verify MCP Server is working:

```bash
# Test connection
curl http://localhost:3000/health
```

#### Register MCP with Claude Code

Add to Claude Code settings:

**macOS/Linux:**
```bash
nano ~/.claude/config.json
```

**Windows:**
```powershell
notepad "$env:USERPROFILE\.claude\config.json"
```

Add MCP server configuration:

```json
{
  "mcpServers": {
    "tenable": {
      "url": "http://localhost:3000",
      "enabled": true
    }
  }
}
```

### Method 2: Direct API Authentication

Use environment variables for direct API access (no MCP required).

#### Generate Tenable API Keys

1. Log into Tenable:
   - **Cloud:** [cloud.tenable.com](https://cloud.tenable.com)
   - **On-Prem:** Your Tenable Security Center URL

2. Navigate to API Keys:
   - Click your **profile icon** (top right)
   - Select **My Account**
   - Click **API Keys** tab
   - Click **Generate** button

3. Copy both keys:
   - **Access Key** (starts with `access-`)
   - **Secret Key** (long random string)

⚠️ **Important:** Save the Secret Key immediately - you won't be able to view it again!

#### Set Environment Variables

**macOS/Linux (Bash/Zsh):**

Add to `~/.bashrc` or `~/.zshrc`:

```bash
# Tenable API Credentials
export TENABLE_ACCESS_KEY="your_access_key_here"
export TENABLE_SECRET_KEY="your_secret_key_here"
```

Reload shell:
```bash
source ~/.bashrc  # or ~/.zshrc
```

**Windows (PowerShell):**

Temporary (current session only):
```powershell
$env:TENABLE_ACCESS_KEY="your_access_key_here"
$env:TENABLE_SECRET_KEY="your_secret_key_here"
```

Persistent (system-wide):
```powershell
[System.Environment]::SetEnvironmentVariable("TENABLE_ACCESS_KEY", "your_access_key_here", "User")
[System.Environment]::SetEnvironmentVariable("TENABLE_SECRET_KEY", "your_secret_key_here", "User")
```

#### Verify API Access

Test your credentials:

```bash
# Test API connection
curl -H "X-ApiKeys: accessKey=$TENABLE_ACCESS_KEY; secretKey=$TENABLE_SECRET_KEY" \
  https://cloud.tenable.com/audit-log/v1/events?limit=1
```

Expected response: JSON with audit log events (or empty array if no recent events).

---

## First Run

### Test the Agent

Run your first audit log review:

```
In Claude Code:
> Run the daily audit log review
```

The agent will:
1. ✅ Authenticate (via MCP or direct API)
2. ✅ Retrieve last 24 hours of audit logs
3. ✅ Analyze events across 8 categories
4. ✅ Classify user activity (Normal/Elevated/Aggressive/Suspicious)
5. ✅ Detect anomalies
6. ✅ Generate comprehensive report

### Expected Output

You should see:

```
Tenable Audit Log Review Agent starting...

Analysis Period: [Today's date - 24h] to [Today's date]
Retrieving audit logs...
✓ Retrieved 1,234 events

Analyzing activity categories...
✓ Authentication & Access (45 events)
✓ User & Permission Management (3 events)
✓ Scan Activity (12 events)
✓ Configuration Changes (0 events)
✓ Data Access & Exports (234 events)
✓ Asset & Tag Management (67 events)
✓ API & Integration Activity (123 events)
✓ Deletion & Cleanup Events (5 events)

Detecting anomalies...
✓ Temporal anomalies: 0
✓ User behavior anomalies: 1
✓ Volume anomalies: 0

Generating report...
✓ Report saved: Tenable-Audit-Log-Review-2026-06-23.md
✓ HTML dashboard: Tenable-Audit-Log-Review-2026-06-23.html
```

### Review Your First Report

Open the generated report:

```bash
# View Markdown report
cat Tenable-Audit-Log-Review-*.md | less

# Open HTML dashboard in browser
open Tenable-Audit-Log-Review-*.html
```

---

## Automation Setup

### Daily Scheduled Reviews

#### Option 1: Cron (macOS/Linux)

```bash
# Edit crontab
crontab -e

# Add daily 8 AM review
0 8 * * * cd ~ && /usr/local/bin/claude code --agent tenable-audit-log-review "Run daily audit log review" >> ~/tenable-audit-reviews/$(date +\%Y-\%m-\%d).log 2>&1
```

Explanation:
- `0 8 * * *` - Run at 8:00 AM every day
- `cd ~` - Change to home directory
- `/usr/local/bin/claude` - Full path to Claude binary
- `>> ~/tenable-audit-reviews/...` - Log output

Create log directory:
```bash
mkdir -p ~/tenable-audit-reviews
```

#### Option 2: Launchd (macOS)

Create a LaunchAgent plist:

```bash
nano ~/Library/LaunchAgents/com.tenable.audit-review.plist
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.tenable.audit-review</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/claude</string>
        <string>code</string>
        <string>--agent</string>
        <string>tenable-audit-log-review</string>
        <string>Run daily audit log review</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>8</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>EnvironmentVariables</key>
    <dict>
        <key>TENABLE_ACCESS_KEY</key>
        <string>YOUR_ACCESS_KEY</string>
        <key>TENABLE_SECRET_KEY</key>
        <string>YOUR_SECRET_KEY</string>
    </dict>
    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/tenable-audit-reviews/audit-review.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/tenable-audit-reviews/audit-review-error.log</string>
</dict>
</plist>
```

Load the LaunchAgent:
```bash
launchctl load ~/Library/LaunchAgents/com.tenable.audit-review.plist
```

#### Option 3: Task Scheduler (Windows)

1. Open **Task Scheduler** (search in Start menu)
2. Click **Create Basic Task...**
3. Name: `Tenable Audit Log Review`
4. Trigger: **Daily** at **8:00 AM**
5. Action: **Start a program**
   - Program: `C:\Program Files\Claude Code\claude.exe`
   - Arguments: `code --agent tenable-audit-log-review "Run daily audit log review"`
   - Start in: `C:\Users\YOUR_USERNAME`
6. Finish and test:
   - Right-click task → **Run**

#### Option 4: GitHub Actions (CI/CD)

Create `.github/workflows/tenable-audit-review.yml`:

```yaml
name: Daily Tenable Audit Review

on:
  schedule:
    - cron: '0 8 * * *'  # 8 AM UTC daily
  workflow_dispatch:  # Allow manual trigger

jobs:
  audit-review:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3
      
      - name: Setup Claude Code
        run: |
          curl -sSL https://claude.ai/install.sh | bash
          
      - name: Run Audit Log Review
        env:
          TENABLE_ACCESS_KEY: ${{ secrets.TENABLE_ACCESS_KEY }}
          TENABLE_SECRET_KEY: ${{ secrets.TENABLE_SECRET_KEY }}
        run: |
          claude code --agent tenable-audit-log-review "Run daily audit log review"
      
      - name: Upload Report Artifact
        uses: actions/upload-artifact@v3
        with:
          name: tenable-audit-report
          path: Tenable-Audit-Log-Review-*.md
          
      - name: Slack Notification (if critical alerts)
        if: contains(env.REPORT_CONTENT, '🔴 CRITICAL')
        uses: slackapi/slack-github-action@v1
        with:
          slack-message: '🚨 Critical findings in today's Tenable audit log review!'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

Add secrets to GitHub repository:
- **Settings** → **Secrets and variables** → **Actions** → **New repository secret**
- Add: `TENABLE_ACCESS_KEY`, `TENABLE_SECRET_KEY`, `SLACK_WEBHOOK_URL`

---

## Output Configuration

### Default Output Location

Reports are saved in the current working directory:
- `Tenable-Audit-Log-Review-YYYY-MM-DD.md` (Markdown)
- `Tenable-Audit-Log-Review-YYYY-MM-DD.html` (HTML dashboard)

### Custom Output Directory

Create a dedicated reports directory:

```bash
# Create directory
mkdir -p ~/tenable-reports

# Run agent with custom directory
cd ~/tenable-reports && claude code --agent tenable-audit-log-review "Run daily audit log review"
```

### Organize by Month

```bash
# Create monthly directories
mkdir -p ~/tenable-reports/$(date +%Y-%m)

# Run and save to monthly folder
cd ~/tenable-reports/$(date +%Y-%m) && claude code --agent tenable-audit-log-review "Run daily audit log review"
```

Example structure:
```
~/tenable-reports/
├── 2026-06/
│   ├── Tenable-Audit-Log-Review-2026-06-01.md
│   ├── Tenable-Audit-Log-Review-2026-06-02.md
│   └── ...
├── 2026-07/
│   └── ...
```

### Generate PDF Reports

**Method 1: Print from HTML (Recommended)**

```bash
# Open HTML in browser
open Tenable-Audit-Log-Review-*.html

# Click "Print to PDF" button (top right)
# Or press Cmd+P → Save as PDF
```

**Method 2: Command Line (Headless Chrome)**

```bash
# Install Chrome/Chromium if not already installed

# Generate PDF
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --headless \
  --disable-gpu \
  --print-to-pdf="Tenable-Audit-Log-Review-$(date +%Y-%m-%d).pdf" \
  "Tenable-Audit-Log-Review-$(date +%Y-%m-%d).html"
```

**Method 3: Pandoc (if installed)**

```bash
# Convert Markdown to PDF
pandoc Tenable-Audit-Log-Review-*.md \
  -o Tenable-Audit-Log-Review-$(date +%Y-%m-%d).pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=1in
```

---

## Troubleshooting

### Common Issues

#### Issue 1: "Agent not found"

**Symptom:**
```
Error: Agent type 'Tenable Audit Log Review' not found
```

**Solution:**
```bash
# Verify agent file exists
ls -la ~/.claude/agents/tenable-audit-log-review.md

# Check frontmatter format
head -20 ~/.claude/agents/tenable-audit-log-review.md

# Ensure 'name:' field is correct
# Should be: name: Tenable Audit Log Review
```

#### Issue 2: "API Authentication Failed"

**Symptom:**
```
Error: Unable to retrieve audit logs. 401 Unauthorized
```

**Solution:**
```bash
# Verify environment variables
echo $TENABLE_ACCESS_KEY
echo $TENABLE_SECRET_KEY

# Test API manually
curl -H "X-ApiKeys: accessKey=$TENABLE_ACCESS_KEY; secretKey=$TENABLE_SECRET_KEY" \
  https://cloud.tenable.com/audit-log/v1/events?limit=1

# Check user has Administrator role in Tenable
```

#### Issue 3: "No events found"

**Symptom:**
```
No events found in specified time window
```

**Solution:**
- Audit logs may be empty (no activity in timeframe)
- Expand time window: `"Audit log review for last 7 days"`
- Verify audit logging is enabled in Tenable settings

#### Issue 4: "Rate limit exceeded"

**Symptom:**
```
Error: 429 Too Many Requests
```

**Solution:**
- Wait 5-10 minutes before retrying
- Use Tenable MCP Server (handles rate limiting)
- Reduce review frequency (run daily instead of hourly)

#### Issue 5: "MCP Server not responding"

**Symptom:**
```
Error: Tenable MCP Server not available
```

**Solution:**
```bash
# Check if MCP server is running
curl http://localhost:3000/health

# Start MCP server
tenable-mcp start

# Or fall back to direct API (set environment variables)
```

### Debug Mode

Enable verbose logging:

```bash
# Set debug environment variable
export CLAUDE_DEBUG=true

# Run agent
claude code --agent tenable-audit-log-review "Run daily audit log review"

# Review logs
tail -f ~/.claude/logs/agent-debug.log
```

---

## Advanced Configuration

### Custom Time Windows

```
# Last 7 days
"Audit log review for last 7 days"

# Specific date range
"Audit log review from June 1 to June 15, 2026"

# Since specific date
"Audit log review since June 1, 2026"

# Yesterday only
"Audit log review for yesterday"
```

### Filter by User

```
# Specific user analysis
"Audit log review for dpickens@sandbox.io in last 48 hours"

# Multiple users
"Audit log review for dpickens@sandbox.io and jsmith@sandbox.io last week"
```

### Focus on Specific Activity

```
# After-hours only
"Audit log review for last week, focus on after-hours activity"

# Configuration changes
"Audit log review showing only configuration changes in June 2026"

# Failed logins
"Audit log review highlighting authentication failures last month"
```

### Custom Classification Thresholds

Edit `agent.md` and adjust thresholds:

```markdown
## Aggressive Classification Threshold
- API calls: >100/hour (default) → Change to >200/hour
- Asset age-out: >50/day (default) → Change to >100/day
```

### Baseline Establishment

For first 30 days, run daily to establish baselines:

```bash
# Day 1-30: Learning mode
for i in {1..30}; do
  claude code --agent tenable-audit-log-review "Run daily audit log review"
  sleep 86400  # Wait 24 hours
done
```

After 30 days, agent will have learned normal patterns and improve anomaly detection accuracy.

---

## Next Steps

✅ **Agent installed and configured**  
✅ **First report generated**  
✅ **Automation scheduled**

### Recommended Actions:

1. **Review first report** - Familiarize yourself with output format
2. **Schedule daily runs** - Set up cron/Task Scheduler for automation
3. **Configure alerts** - Set up Slack/email notifications for critical findings
4. **Establish baselines** - Run daily for 30 days to improve anomaly detection
5. **Integrate with SIEM** - Export JSON to Splunk/Sentinel/QRadar
6. **Document exceptions** - Note expected elevated activity (incident response, audits)

### Additional Resources:

- 📖 **Full Documentation:** [README.md](README.md)
- 🐛 **Report Issues:** [GitHub Issues](https://github.com/dpickenstenable/tenable-audit-log-review-agent/issues)
- 💬 **Community:** [Tenable Community Forums](https://community.tenable.com/)
- 📚 **Tenable API Docs:** [developer.tenable.com](https://developer.tenable.com/)

---

**Setup complete! 🎉**

Run your daily audit log review and strengthen your security posture with AI-powered analysis.
