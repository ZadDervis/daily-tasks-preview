# Daily Sprint Report — Remote Routine

## Objective
Query Jira for the current sprint tasks assigned to each of the 4 team members, build an up-to-date sprint-report.html in the same dark-theme style, save it locally, and push it back to this GitHub repo.

## Step 1 — Fetch Jira sprint issues
Use `searchJiraIssuesUsingJql` with this JQL:
```
project in (ACADEMY, CAIC) AND sprint in openSprints() AND assignee is not EMPTY ORDER BY assignee ASC, priority ASC
```
Request fields: `summary`, `assignee`, `status`, `priority`, `key`.

The 4 team members to cover:
- Baraa Dervis
- Mohamed Kharaba
- Mellaoui Mohamed
- Tareq Nassry

Group all returned issues by assignee display name. Skip any issue not assigned to one of these four.

## Step 2 — Map statuses and priorities
Status → CSS class:
- "In Progress" → `status-progress`
- "To Do" / "Planned" / "Open" / "Backlog" → `status-planned`
- "Tech Review" / "In Review" / "Code Review" → `status-review`
- "Re-Opened" / "Reopened" → `status-reopened`
- "Done" / "Closed" / "Resolved" → `status-done`
- "Ready for Deploy" / "Ready Deploy" / "Staging" → `status-deploy`

Priority → CSS class:
- "Highest" → `prio-highest`
- "High" → `prio-high`
- "Medium" → `prio-medium`
- "Low" → `prio-low`
- "Lowest" → `prio-lowest`

## Step 3 — Generate HTML
Produce a complete self-contained HTML file. Update the title date to today's date.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sprint Report — {TODAY_DATE}</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: 'Segoe UI', system-ui, sans-serif; background: #0f1117; color: #e2e8f0; padding: 32px; min-height: 100vh; }
  h1 { font-size: 22px; font-weight: 700; color: #fff; margin-bottom: 4px; }
  .subtitle { font-size: 13px; color: #94a3b8; margin-bottom: 28px; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-bottom: 28px; }
  .card { background: #1e2231; border-radius: 12px; padding: 20px; border: 1px solid #2d3348; }
  .card h2 { font-size: 14px; font-weight: 600; color: #cbd5e1; margin-bottom: 14px; display: flex; align-items: center; gap: 8px; }
  .card h2 span.count { background: #334155; color: #94a3b8; font-size: 11px; padding: 2px 7px; border-radius: 99px; }
  .task-list { list-style: none; }
  .task-list li { display: flex; align-items: flex-start; gap: 8px; padding: 6px 0; border-bottom: 1px solid #2d3348; font-size: 12px; line-height: 1.4; }
  .task-list li:last-child { border-bottom: none; }
  .badge { display: inline-block; padding: 2px 7px; border-radius: 99px; font-size: 10px; font-weight: 600; white-space: nowrap; flex-shrink: 0; }
  .status-planned  { background:#1e3a5f; color:#60a5fa; }
  .status-progress { background:#1c3a2e; color:#34d399; }
  .status-review   { background:#2d2a1e; color:#fbbf24; }
  .status-reopened { background:#3b1f1f; color:#f87171; }
  .status-done     { background:#1f2d2a; color:#6ee7b7; }
  .status-deploy   { background:#2d1f3b; color:#c084fc; }
  .prio-highest { color:#f87171; font-weight:700; }
  .prio-high    { color:#fb923c; font-weight:600; }
  .prio-medium  { color:#94a3b8; }
  .prio-low     { color:#64748b; }
  .prio-lowest  { color:#475569; }
  .chart-card { background: #1e2231; border-radius: 12px; padding: 20px; border: 1px solid #2d3348; margin-bottom: 24px; }
  .chart-card h2 { font-size: 14px; font-weight: 600; color: #cbd5e1; margin-bottom: 16px; }
  .chart-wrap { height: 220px; position: relative; }
  .summary-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 24px; }
  .stat { background: #1e2231; border: 1px solid #2d3348; border-radius: 10px; padding: 14px 16px; text-align: center; }
  .stat .num { font-size: 28px; font-weight: 700; color: #fff; }
  .stat .label { font-size: 11px; color: #64748b; margin-top: 3px; }
  .stat .name { font-size: 12px; color: #94a3b8; font-weight: 600; margin-top: 2px; }
</style>
</head>
<body>
<h1>Sprint Task Report</h1>
<p class="subtitle">{TODAY_DATE} · Zad Academy · 4 team members · {TOTAL_TASKS} total tasks</p>
<div class="summary-row">{SUMMARY_CARDS}</div>
<div class="chart-card">
  <h2>Task Distribution by Status</h2>
  <div class="chart-wrap"><canvas id="barChart"></canvas></div>
</div>
<div class="grid">{MEMBER_CARDS}</div>
<script>
const ctx = document.getElementById('barChart').getContext('2d');
new Chart(ctx, {
  type: 'bar',
  data: {
    labels: {CHART_LABELS},
    datasets: [
      { label: 'Done',                 data: {CHART_DONE},     backgroundColor: '#059669' },
      { label: 'In Progress',          data: {CHART_PROGRESS}, backgroundColor: '#2563eb' },
      { label: 'Tech Review / Deploy', data: {CHART_REVIEW},   backgroundColor: '#d97706' },
      { label: 'Re-Opened',            data: {CHART_REOPENED}, backgroundColor: '#dc2626' },
      { label: 'Planned',              data: {CHART_PLANNED},  backgroundColor: '#374151' }
    ]
  },
  options: {
    responsive: true, maintainAspectRatio: false,
    plugins: { legend: { labels: { color: '#94a3b8', font: { size: 11 } } } },
    scales: {
      x: { stacked: true, ticks: { color: '#94a3b8', font: { size: 11 } }, grid: { color: '#2d3348' } },
      y: { stacked: true, ticks: { color: '#94a3b8', font: { size: 11 }, stepSize: 1 }, grid: { color: '#2d3348' } }
    }
  }
});
</script>
</body>
</html>
```

## Step 4 — Save the file
Write the generated HTML to:
`E:\ZAD\Claude\Cowork\daily-tasks-routine\sprint-report.html`
(bash: `/sessions/*/mnt/daily-tasks-routine/sprint-report.html`)

## Step 5 — Commit and push to GitHub
```bash
# Try from mounted local folder first
cd /sessions/*/mnt/daily-tasks-routine
git config user.name "ZadDervis"
git config user.email "dervis@salihamel.com.tr"
git add sprint-report.html
git commit -m "chore: daily sprint report {TODAY_DATE}"
git push https://ZadDervis:${GITHUB_PAT}@github.com/ZadDervis/daily-tasks-preview.git main
```

If the push fails (lock file / missing objects), fall back:
1. Clone repo to `/tmp/daily-tasks-preview-push`
2. Copy the new `sprint-report.html` into it
3. Commit and push from `/tmp`

## Success criteria
- `sprint-report.html` reflects today's live Jira sprint data
- File is visible at https://github.com/ZadDervis/daily-tasks-preview/blob/main/sprint-report.html
- If Jira returns 0 issues, write a minimal "No active sprint issues found" page
