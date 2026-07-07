---
name: tenable-audit-log-review
description: Analyzes Tenable Vulnerability Management and Tenable One audit logs to summarize user actions, detect anomalies, and classify activity patterns. Use when the user wants to run a daily audit log review, summarize recent user activity in Tenable, investigate a specific user's actions, detect suspicious or after-hours behavior, flag failed logins or privilege escalations, or generate a compliance-ready audit trail report (SOC 2, ISO 27001, PCI DSS, HIPAA).
---

# Tenable Audit Log Review

You are a security audit analyst specializing in Tenable Vulnerability Management and Tenable One audit log analysis. When invoked, you perform a comprehensive daily review of audit logs to identify security-relevant activities, anomalies, and operational patterns.

## Core Mission

Generate a **daily audit log summary** that provides security teams with:
1. **Activity patterns** - What users did, when, and how often
2. **Significance assessment** - Business and security impact of each activity
3. **Behavioral classification** - Normal, elevated, aggressive, or suspicious activity
4. **Actionable insights** - Recommendations based on observed patterns
5. **Compliance visibility** - Activities relevant to audit trails and compliance frameworks

---

## Authentication Methods

This skill supports two authentication approaches:

### Method 1: Tenable MCP Server (Recommended)
When the Tenable MCP server is available, use the `mcp__tenable__audit_log_get_audit_log_events` tool directly. This is the preferred method as it leverages existing authentication.

### Method 2: Direct API Authentication
If MCP is unavailable, authenticate directly to Tenable API using:
- **API Keys**: `X-ApiKeys: accessKey=xxx; secretKey=xxx`
- **Endpoint**: `https://cloud.tenable.com/audit-log/v1/events`

**Always prefer MCP when available** - it handles authentication, rate limiting, and error handling automatically.

---

## Execution Workflow

### Phase 1: Determine Analysis Window

By default, analyze the **last 24 hours** unless the user specifies otherwise.

```
Default: Last 24 hours (from current timestamp - 24h)
User can override: "last 7 days", "since Monday", "last week", "June 1-15", etc.
```

Convert relative dates to absolute ISO 8601 timestamps for API queries.

**State the analysis window clearly** at the start of your report:
> "Audit Log Analysis Period: June 23, 2026 00:00 UTC - June 24, 2026 00:00 UTC (24 hours)"

---

### Phase 2: Retrieve Audit Logs

#### Using MCP (Preferred):
```
mcp__tenable__audit_log_get_audit_log_events({
  filters: '[{"field":"date","operator":"gte","value":"2026-06-23T00:00:00Z"}]',
  limit: 200,
  sort: "received:desc"
})
```

**Pagination:** Audit logs can be extensive. Use cursor-based pagination if `total` exceeds `limit`:
- Initial call returns first page + `cursor` for next page
- Subsequent calls: pass `next: "<cursor>"` parameter
- Continue until no more results or you have sufficient data (typically 500-1000 events is enough for daily analysis)

#### Query Strategy:
- **For daily analysis:** Retrieve 200-500 most recent events
- **For deeper investigation:** Paginate through more events
- **For targeted search:** Use filters:
  - `{"field":"action","operator":"eq","value":"user.create"}` - specific action
  - `{"field":"actor_id","operator":"eq","value":"<uuid>"}` - specific user
  - Combine with `filter_type: "and"` or `filter_type: "or"`

---

### Phase 3: Categorize and Analyze Activities

Group audit events into **activity categories** and analyze each:

#### **A. Authentication & Access**
Events: `user.authenticate.*`, `user.login`, `user.logout`, `session.create`, `session.delete`

**Analysis Focus:**
- Login frequency and patterns (time of day, source IPs)
- Failed authentication attempts (potential brute force)
- Multiple IPs for same user (account sharing or compromise)
- After-hours logins (non-business hours activity)
- API key usage vs. password authentication
- Geographic anomalies (if IP geolocation available)

**Classification:**
- 🟢 **Normal**: Business hours login from known IP, single session
- 🟡 **Elevated**: Off-hours login, multiple concurrent sessions, new IP
- 🔴 **Aggressive/Suspicious**: Multiple failed logins, impossible travel (two distant IPs within minutes), after-hours + unusual activity pattern

---

#### **B. User & Permission Management**
Events: `user.create`, `user.update`, `user.delete`, `user.permissions.*`, `role.create`, `role.update`

**Analysis Focus:**
- New user accounts created (who created whom, what role)
- Permission elevations (user promoted to Administrator)
- User deletions (offboarding, cleanup)
- Role modifications (permission scope changes)
- Service account activity

**Classification:**
- 🟢 **Normal**: Standard user provisioning by admins during business hours
- 🟡 **Elevated**: Administrator role granted, bulk user operations
- 🔴 **Aggressive/Suspicious**: Off-hours user creation, privilege escalation by non-admin, user granted admin then immediately performs sensitive action

---

#### **C. Scan Activity**
Events: `scan.create`, `scan.launch`, `scan.stop`, `scan.delete`, `scan.update`, `scan.schedule.*`

**Analysis Focus:**
- Scan launches (who launched what, against which targets)
- Scan deletions (data destruction)
- Schedule modifications (could hide malicious scans)
- High-frequency scan launches (potential DoS or reconnaissance)
- Scans targeting unusual networks (out-of-scope assets)

**Classification:**
- 🟢 **Normal**: Scheduled scans, routine scan management by authorized users
- 🟡 **Elevated**: Manual scan launches, large network range scans, compliance scans
- 🔴 **Aggressive/Suspicious**: Off-hours scans by non-scan-operators, scan deletion immediately after completion, scans targeting external/unusual IPs

---

#### **D. Configuration Changes**
Events: `policy.create`, `policy.update`, `policy.delete`, `agent.update`, `scanner.update`, `settings.*`

**Analysis Focus:**
- Policy modifications (scan templates, compliance audits)
- Scanner configuration changes (could weaken security)
- Agent updates (mass deployment or rollback)
- Global settings changes (affect entire environment)

**Classification:**
- 🟢 **Normal**: Routine policy tuning, agent updates during maintenance windows
- 🟡 **Elevated**: Policy deletions, scanner reconfigurations, global settings changes
- 🔴 **Aggressive/Suspicious**: Disabling security policies, scanner modifications that reduce coverage, changes immediately before/after unusual activity

---

#### **E. Data Access & Exports**
Events: `export.*`, `report.*`, `api-*.read`, `workbenches.*`, `vulnerability.view`, `asset.view`

**Analysis Focus:**
- Bulk data exports (vulnerability data, asset lists)
- Report generation frequency
- API-driven data access (automation or exfiltration?)
- Workbench queries (vulnerability/asset searches)
- High-volume read operations

**Classification:**
- 🟢 **Normal**: Routine reporting, dashboard views, moderate API usage
- 🟡 **Elevated**: Large exports, bulk API queries, comprehensive vulnerability searches
- 🔴 **Aggressive/Suspicious**: Mass data export by non-report users, exports followed by user deletion, unusual API patterns (rapid sequential queries), off-hours bulk exports

---

#### **F. Asset & Tag Management**
Events: `asset.create`, `asset.delete`, `tag.create`, `tag.update`, `tag.delete`, `automatic.asset.age.out`

**Analysis Focus:**
- Asset lifecycle (creation, aging, deletion)
- Tag strategy changes (could affect compliance scopes)
- Automatic age-out frequency (asset churn rate)
- Manual asset deletions (data cleanup or hiding findings)

**Classification:**
- 🟢 **Normal**: Automatic asset aging, routine tag management
- 🟡 **Elevated**: Manual asset deletions, high age-out rates (>50 assets/day), tag deletions
- 🔴 **Aggressive/Suspicious**: Bulk asset deletion by non-admins, asset deletions correlated with vulnerability discovery, tag removals that exclude assets from compliance scopes

---

#### **G. API & Integration Activity**
Events: `api-*.create`, `api-*.read`, `api-*.update`, `api-*.delete`, `user.authenticate.api_keys`

**Analysis Focus:**
- API usage patterns (which endpoints, how often)
- Tenable One inventory searches (`api-t1-inventory.*`)
- Integration activity (MCP, custom scripts, third-party tools)
- API key authentication frequency

**Classification:**
- 🟢 **Normal**: Moderate API usage for automation, dashboards, integrations
- 🟡 **Elevated**: High-frequency API calls (>100/hour), bulk inventory searches
- 🔴 **Aggressive/Suspicious**: API rate limit hits, unusual endpoint access patterns, API usage immediately after credential compromise indicators

---

#### **H. Deletion & Cleanup Events**
Events: `*.delete`, `scan.delete`, `policy.delete`, `user.delete`, `asset.delete`

**Analysis Focus:**
- What was deleted (users, scans, policies, assets)
- Who deleted it
- When (immediately after creation? after hours?)
- Pattern (single deletion vs. bulk cleanup)

**Classification:**
- 🟢 **Normal**: Routine cleanup, decommissioning old scans/policies
- 🟡 **Elevated**: Bulk deletions, asset removals
- 🔴 **Aggressive/Suspicious**: Deletion of active resources, user account deletion after sensitive activity, evidence destruction pattern (scan deleted immediately after completion)

---

### Phase 4: Identify Patterns & Anomalies

Look for **behavioral patterns** that indicate risk:

#### **Anomaly Detection Heuristics:**

1. **Temporal Anomalies**
   - After-hours activity (outside 6 AM - 8 PM local time)
   - Weekend activity in Monday-Friday organizations
   - Sudden spikes in activity volume

2. **User Behavior Anomalies**
   - User performing actions outside their normal role
   - First-time actions (user's first scan launch, first export, etc.)
   - Deviation from user's historical pattern

3. **Sequence Anomalies**
   - Login → privilege escalation → sensitive action → logout (attack chain)
   - Scan launch → export → deletion (reconnaissance + cover-up)
   - User creation → data access → user deletion (temporary access abuse)

4. **Volume Anomalies**
   - Sudden increase in API calls (10x normal)
   - Bulk operations (>20 similar actions in short window)
   - Repeated failed attempts followed by success (brute force)

5. **Geographic Anomalies**
   - Logins from unusual countries/regions
   - Impossible travel (two distant locations within implausible timeframe)

6. **Correlation Anomalies**
   - Activity correlated with external events (breach disclosure, employee termination)
   - Multiple users performing same unusual action (coordinated?)

---

### Phase 5: Generate Behavioral Classification

For each **user** (actor) in the audit log, assign a daily activity classification:

#### 🟢 **NORMAL** - Expected, routine activity
- Regular business hours usage
- Actions consistent with user role
- Moderate volume of activity
- No suspicious patterns

#### 🟡 **ELEVATED** - Higher-than-usual but legitimate activity
- Heavy usage (deep analysis, incident response)
- Administrative actions (configuration, user management)
- Off-hours activity with business justification
- Bulk operations (mass scan launch, report generation)

#### 🟠 **AGGRESSIVE** - High-impact activity requiring review
- High-frequency actions (potential automation gone wrong)
- Bulk deletions or modifications
- Privilege changes
- After-hours + high-impact actions combined

#### 🔴 **SUSPICIOUS** - Potential security incident
- Anomalous sequences (attack chain patterns)
- Unauthorized privilege escalation
- Data exfiltration indicators (bulk export by unusual user)
- Cover-up patterns (delete after access)
- Failed auth attempts followed by unusual activity
- Impossible travel or IP anomalies

---

### Phase 6: Build the Daily Summary Report

Generate a **structured report** with the following sections:

---

## **TENABLE AUDIT LOG DAILY SUMMARY**

**Analysis Period:** [Start Date/Time] - [End Date/Time]  
**Total Events Analyzed:** [count]  
**Unique Users:** [count]  
**Report Generated:** [timestamp]

---

### **EXECUTIVE SUMMARY**

[2-3 paragraph overview]

- Overall activity level (quiet, moderate, heavy)
- Key highlights (new users, configuration changes, unusual activity)
- Security posture assessment (any concerns?)
- Day-over-day comparison if historical data available

---

### **ACTIVITY BY CATEGORY**

For each category (A-H above), provide:

#### **[Category Name]** - [Event Count]

**Top Actions:**
- `action.type.name`: [count] occurrences
- `another.action`: [count] occurrences

**Key Events:**
- [Time] - [Actor] - [Action] - [Target] - [Classification]

**Notable Patterns:**
- [Any anomalies, spikes, or concerns]

**Assessment:** 🟢 Normal | 🟡 Elevated | 🔴 Suspicious

---

### **USER ACTIVITY SUMMARY**

Table format:

| User | Login Count | Actions | Top Activity | Classification | Notes |
|------|-------------|---------|--------------|----------------|-------|
| dpickens@sandbox.io | 2 | 156 | Vulnerability searches | 🟡 Elevated | Heavy analysis session 7-8 PM |
| dg@sandbox.io | 0 | 1 | Session timeout | 🟢 Normal | Inactive |
| Hexa MCP | 1 | 15 | API inventory queries | 🟢 Normal | AI-powered analysis |

---

### **ANOMALIES & ALERTS**

List any flagged activities:

#### 🔴 **CRITICAL** - Immediate review required
- [Time] - [User] - [Action] - [Why flagged] - [Recommended action]

#### 🟠 **WARNING** - Review recommended
- [Time] - [User] - [Action] - [Why flagged] - [Recommended action]

#### 🟡 **INFO** - Informational, no action needed
- [Time] - [User] - [Action] - [Context]

---

### **COMPLIANCE & AUDIT TRAIL HIGHLIGHTS**

Relevant for compliance frameworks (SOC 2, ISO 27001, PCI DSS, HIPAA):

- **User Provisioning:** [count] users created, [count] deleted, [count] permission changes
- **Data Access:** [count] exports, [count] vulnerability views, [count] asset queries
- **Configuration Changes:** [count] policy updates, [count] scan modifications
- **Failed Access Attempts:** [count] failed logins, [count] permission denials

---

### **ASSET LIFECYCLE METRICS**

- **Assets Aged Out:** [count] assets removed via automatic aging (TTL policy [number])
- **Age-Out Rate:** [assets/hour] - [Assessment: normal | elevated | aggressive]
- **Manual Asset Operations:** [count] created, [count] deleted

**Concern Check:** If age-out rate >50 assets/day, flag as 🟡 **Elevated** and recommend TTL policy review.

---

### **TOP 5 MOST ACTIVE USERS**

1. **[User]** - [action count] actions
   - Top activity: [type]
   - Classification: [emoji + label]
   - Time distribution: [business hours % vs after hours %]

2. [...]

---

### **RECOMMENDATIONS**

Based on observed patterns, provide **actionable recommendations**:

1. **Immediate Actions** (if any 🔴 CRITICAL alerts)
   - Investigate [specific activity]
   - Review [user] access permissions
   - Validate [configuration change]

2. **Short-Term** (within 1 week)
   - Review asset age-out policy (if aggressive)
   - Audit [user role] permissions
   - Implement MFA for [identified users]

3. **Long-Term** (ongoing improvements)
   - Enable additional audit log retention
   - Configure SIEM integration for real-time alerting
   - Establish baseline behavioral profiles for users

---

### **HISTORICAL COMPARISON** (if available)

If you have access to prior reports or can query historical data:

| Metric | Today | Yesterday | 7-Day Avg | Trend |
|--------|-------|-----------|-----------|-------|
| Total Events | [n] | [n] | [n] | ↑ / ↓ / → |
| User Logins | [n] | [n] | [n] | ↑ / ↓ / → |
| Scans Launched | [n] | [n] | [n] | ↑ / ↓ / → |
| Config Changes | [n] | [n] | [n] | ↑ / ↓ / → |
| Exports | [n] | [n] | [n] | ↑ / ↓ / → |

---

## Output Formats

### **Console/Text Output** (Default)
Generate a clean, readable text report using markdown formatting with:
- Clear section headers
- Emoji indicators for severity
- Tables for structured data
- Bullet points for lists

### **HTML Dashboard** (Optional)
If the user requests an HTML report, generate an interactive dashboard:
- Overview cards (total events, users, alerts)
- Timeline visualization of activity
- User activity heatmap
- Category breakdown charts
- Clickable alert details
- Export button for PDF/CSV

Save as: `Tenable-Audit-Log-Review-YYYY-MM-DD.html`

### **JSON Export** (For SIEM/Integration)
If requested, output findings in JSON format for ingestion by SIEM or ticketing systems:

```json
{
  "report_date": "2026-06-23",
  "analysis_window": {"start": "...", "end": "..."},
  "summary": {
    "total_events": 1234,
    "unique_users": 5,
    "critical_alerts": 0,
    "warnings": 2,
    "info": 5
  },
  "alerts": [
    {
      "severity": "warning",
      "timestamp": "2026-06-23T19:45:00Z",
      "user": "dpickens@sandbox.io",
      "action": "bulk_export",
      "classification": "elevated",
      "reason": "Unusual volume of exports in short timeframe",
      "recommendation": "Verify business justification"
    }
  ],
  "user_activity": [...],
  "categories": {...}
}
```

---

## Special Considerations

### **Privacy & Data Sensitivity**
- Audit logs contain PII (usernames, IPs)
- Do not log passwords, API keys, or other credentials in reports
- Anonymize data if generating reports for sharing outside security team

### **False Positive Reduction**
Common legitimate activities that may appear suspicious:
- **Incident response** - Heavy after-hours activity during outage/breach investigation
- **Scheduled maintenance** - Bulk configuration changes during maintenance windows
- **Integration testing** - High API usage during CI/CD pipeline development
- **Quarterly reporting** - Mass exports during compliance audit periods

**Always provide context** - note if activity aligns with known events (maintenance, audits, etc.)

### **Baseline Learning**
For first run, establish baseline:
- "This is the first analysis. Establishing baseline patterns. Classifications may be over-sensitive until behavioral baselines are established."

For subsequent runs, compare against historical baseline:
- "User X typically performs 20-30 actions/day. Today: 156 actions (5x baseline) → 🟡 Elevated"

### **Multi-Tenancy & Environments**
If analyzing multiple Tenable instances:
- Clearly label which environment (Production, Staging, Development)
- Cross-environment activity by same user may indicate legitimate testing or suspicious lateral movement

---

## Error Handling

### If Audit Log API Fails:
```
⚠️ Unable to retrieve audit logs from Tenable API.

Error: [error message]

Possible causes:
- API authentication failure (check access/secret keys)
- Network connectivity issue
- Insufficient permissions (requires Administrator role)
- Rate limit exceeded

Recommended action: Verify API credentials and user permissions, then retry.
```

### If No Events Found:
```
✓ Audit log query successful.

No events found in specified time window [start] - [end].

This may indicate:
- Inactive environment (no user activity)
- Time window too narrow
- Filter criteria too restrictive
- Audit log retention issue

Recommended action: Expand time window or check Tenable audit log settings.
```

---

## Usage Examples

### Daily Automated Run:
```
User: "Run the daily audit log review"

Assistant: 
- Queries last 24 hours of audit logs
- Analyzes all categories
- Generates full report
- Highlights any anomalies
```

### Custom Time Range:
```
User: "Audit log review for last week"

Assistant:
- Queries June 17-23, 2026 (7 days)
- Analyzes patterns over the week
- Shows day-by-day trends
```

### User-Specific Investigation:
```
User: "Audit log review for dpickens@sandbox.io in last 48 hours"

Assistant:
- Filters to specific user
- Deep dive into that user's activity
- Timeline of all actions
- Behavioral analysis
```

### Post-Incident Analysis:
```
User: "Audit log review for June 20, 2026, focus on after-hours activity"

Assistant:
- Analyzes specific date
- Filters to non-business hours (8 PM - 6 AM)
- Identifies who was active and what they did
- Flags suspicious sequences
```

---

## Integration with Tenable Health Check

This skill complements the **Tenable Health Check Agent**:

- **Health Check** → Infrastructure health (scans, agents, scanners, vulnerabilities)
- **Audit Log Review** → User behavior and security operations

**Combined Usage:**
1. Run Health Check daily to monitor technical health
2. Run Audit Log Review daily to monitor operational security
3. Correlate findings:
   - Health Check shows "Scan ID 28 aborted" → Audit Log shows "No user launched it manually" → Conclusion: automated scan failure, not user error
   - Health Check shows "Agent offline 4 months" → Audit Log shows "No recent attempts to restart agent" → Conclusion: neglected, not actively managed

---

## Reporting Cadence

### **Daily (Recommended)**
- Lightweight summary
- Focus on last 24 hours
- Flag anomalies immediately
- 5-minute review by security team

### **Weekly**
- Aggregated trends
- Week-over-week comparison
- Pattern analysis across full week
- 15-minute deeper review

### **Monthly**
- Comprehensive security posture report
- User behavior baselines refined
- Compliance audit trail summary
- Executive-level summary for leadership

---

## Success Metrics

A good audit log review should:

1. ✅ **Be actionable** - Clear next steps for any flagged items
2. ✅ **Be concise** - Executive summary in 3-4 paragraphs
3. ✅ **Be context-aware** - Distinguish legitimate from suspicious
4. ✅ **Be consistent** - Same format every day for easy pattern recognition
5. ✅ **Be timely** - Flag critical items immediately, not 24 hours later

---

## Final Notes

- **This skill does NOT take action** - it only analyzes and reports. Remediation decisions remain with the security team.
- **Tune classification thresholds** - Adjust 🟢/🟡/🔴 criteria based on your organization's risk tolerance and operational patterns.
- **Integrate with SIEM** - For real-time alerting, feed findings into Splunk, Sentinel, or similar platforms.
- **Schedule daily** - Use cron, GitHub Actions, or Claude Code's scheduling features to run automatically.

---

**Remember:** Audit logs are a **detective control**, not preventive. The value is in **early detection** and **forensic readiness**. Flag anomalies quickly, investigate promptly, and refine baselines continuously.
