---
type: fitness-xp-milestone
tags:
  - fitness
  - visualization
  - milestones
  - xp
updated: 2025-10-16
---

# 🎯 XP MILESTONE TRACKER

> Track your journey to the tablet setup with visual progress

**[[Dashboard|← Back to Dashboard]]** | **[[Tracker Visualizations|All Visualizations]]**

---

## 📈 CUMULATIVE XP PROGRESS

### Your Journey to 36,000 XP
```tracker
searchType: frontmatter
searchTarget: total-xp
folder: "Fitness Quest/Daily Logs"
line:
    title: "Daily XP Progress"
    yAxisLabel: "XP per Day"
    lineColor: "#8b5cf6"
    showLegend: false
    fillGap: true
```

**Note:** This shows daily XP earned. Total accumulated XP is shown in the summary below.

### Current Progress Summary
```tracker
searchType: frontmatter
searchTarget: total-xp
folder: "Fitness Quest/Daily Logs"
summary:
    template: "🎮 Total XP Earned: {{sum()}}"
    style: "font-size:28px;color:#8b5cf6;font-weight:bold;margin:20px 0;"
```

---

## 🎯 MILESTONE CHECKPOINTS

### 🖊️ Milestone 1: Smart Pen (5,000 XP)
**Target:** 5,000 XP (~1 month)
**Cost:** ~97€
**Token Threshold:** 15 tokens

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const totalXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

const progress = Math.min(100, Math.floor((totalXP / 5000) * 100));
const bar = "█".repeat(Math.floor(progress / 2)) + "░".repeat(50 - Math.floor(progress / 2));

if (totalXP >= 5000) {
  dv.paragraph("✅ **UNLOCKED!** You can buy the Smart Pen!");
} else {
  dv.paragraph("```");
  dv.paragraph(bar);
  dv.paragraph(`${totalXP}/5,000 XP (${progress}%)`);
  dv.paragraph("```");
  dv.paragraph(`**Need:** ${5000 - totalXP} more XP`);
}
```

---

### ⌨️ Milestone 2: Keyboard Budget (11,500 XP)
**Target:** 11,500 XP (~2 months)
**Budget:** 120€
**Token Threshold:** 30 tokens

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const totalXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

const progress = Math.min(100, Math.floor((totalXP / 11500) * 100));
const bar = "█".repeat(Math.floor(progress / 2)) + "░".repeat(50 - Math.floor(progress / 2));

if (totalXP >= 11500) {
  dv.paragraph("✅ **UNLOCKED!** Choose your keyboard!");
} else {
  dv.paragraph("```");
  dv.paragraph(bar);
  dv.paragraph(`${totalXP}/11,500 XP (${progress}%)`);
  dv.paragraph("```");
  dv.paragraph(`**Need:** ${11500 - totalXP} more XP`);
}
```

---

### 📲 Milestone 3: XIAOMI PAD 7 PRO (36,000 XP)
**Target:** 36,000 XP (~6 months)
**Cost:** ~429€
**Token Threshold:** 70 tokens

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const totalXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

const progress = Math.min(100, Math.floor((totalXP / 36000) * 100));
const bar = "█".repeat(Math.floor(progress / 2)) + "░".repeat(50 - Math.floor(progress / 2));

if (totalXP >= 36000) {
  dv.paragraph("✅ **UNLOCKED!** 🎉🎉🎉 TABLET TIME!");
  dv.paragraph("**YOU DID IT! GO BUY IT NOW!**");
} else {
  dv.paragraph("```");
  dv.paragraph(bar);
  dv.paragraph(`${totalXP}/36,000 XP (${progress}%)`);
  dv.paragraph("```");
  dv.paragraph(`**Need:** ${36000 - totalXP} more XP`);
}
```

---

## 📅 TIME PROJECTIONS

### Based on Your Current Pace

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");

if (logs.length >= 7) {
  const logsArray = logs.array().sort((a, b) => b.date - a.date);
  const last7Days = logsArray.slice(0, 7);
  const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);
  const avgXP = Math.floor(last7Days.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) / 7);

  dv.header(3, "📊 7-Day Average");
  dv.paragraph(`**Average XP/day:** ${avgXP}`);
  dv.paragraph("");

  // Calculate days to each milestone
  const milestones = [
    { name: "Smart Pen", xp: 5000 },
    { name: "Keyboard", xp: 11500 },
    { name: "Tablet", xp: 36000 }
  ];

  dv.header(3, "🎯 Estimated Timeline");

  for (const milestone of milestones) {
    if (totalXP >= milestone.xp) {
      dv.paragraph(`✅ **${milestone.name}:** Already unlocked!`);
    } else if (avgXP > 0) {
      const xpNeeded = milestone.xp - totalXP;
      const daysToGo = Math.ceil(xpNeeded / avgXP);
      const weeksToGo = Math.ceil(daysToGo / 7);
      const estimatedDate = dv.date('today').plus({ days: daysToGo }).toFormat('yyyy-MM-dd');

      dv.paragraph(`🔒 **${milestone.name}:** ~${daysToGo} days (~${weeksToGo} weeks)`);
      dv.paragraph(`   Expected: ${estimatedDate}`);
      dv.paragraph("");
    }
  }

  // Show what's needed to stay on track
  dv.header(3, "💡 Stay On Track");
  const daysToTablet = totalXP < 36000 && avgXP > 0 ? Math.ceil((36000 - totalXP) / avgXP) : 0;

  if (daysToTablet > 0) {
    if (avgXP >= 200) {
      dv.paragraph("✅ **Great pace!** You're on track for 6-month goal!");
    } else if (avgXP >= 150) {
      dv.paragraph("🟡 **Good pace!** Consider pushing a bit more for protein/steps.");
    } else {
      dv.paragraph("🔴 **Behind target!** Aim for 200 XP/day average.");
      dv.paragraph(`**Target:** 200 XP/day = Tablet in ~180 days (6 months)`);
    }
  }
} else {
  dv.paragraph("**Track for at least 7 days to see projections!**");
}
```

---

## 🎮 XP EARNING BREAKDOWN

### Last 30 Days
```tracker
searchType: frontmatter
searchTarget: total-xp
folder: "Fitness Quest/Daily Logs"
startDate: 2025-09-16
bar:
    title: "Daily XP (Last 30 Days)"
    yAxisLabel: "XP"
    barColor: "#8b5cf6"
```

### Monthly XP Comparison
```tracker
searchType: frontmatter
searchTarget: total-xp
folder: "Fitness Quest/Daily Logs"
summary:
    template: "This Month Total: {{sum()}} XP"
    style: "font-size:20px;color:#8b5cf6;font-weight:bold;"
```

---

## 🔥 WEEKLY XP TRENDS

### Weekly XP Totals
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date, 'desc');

if (logs.length > 0) {
  const logsArray = logs.array();

  // Group by week
  const weeks = {};
  for (const log of logsArray) {
    const date = dv.date(log.date);
    if (!date) continue;

    const weekStart = date.minus({ days: date.weekday });
    const weekKey = weekStart.toFormat('yyyy-MM-dd');

    if (!weeks[weekKey]) {
      weeks[weekKey] = { xp: 0, count: 0 };
    }
    weeks[weekKey].xp += log["total-xp"] || 0;
    weeks[weekKey].count++;
  }

  // Display table
  const weekData = Object.entries(weeks)
    .sort((a, b) => b[0].localeCompare(a[0]))
    .slice(0, 8)
    .map(([week, data]) => {
      const tier = data.xp >= 450 ? "🥇 Gold" :
                   data.xp >= 350 ? "🥈 Silver" :
                   data.xp >= 250 ? "🥉 Bronze" : "⚪ None";
      return [week, data.count, data.xp, tier];
    });

  dv.table(
    ["Week Starting", "Days Tracked", "Weekly XP", "Reward Tier"],
    weekData
  );
} else {
  dv.paragraph("**No data yet!**");
}
```

---

## 💪 MOTIVATION METRICS

### Your Consistency Score

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const logsArray = logs.array();
const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);
const daysTracked = logs.length;
const avgXP = daysTracked > 0 ? Math.floor(totalXP / daysTracked) : 0;

// Calculate perfect days (200+ XP)
const perfectDays = logsArray.filter(p => p["total-xp"] >= 200).length;
const goodDays = logsArray.filter(p => p["total-xp"] >= 150).length;
const consistencyScore = daysTracked > 0 ? Math.floor((perfectDays / daysTracked) * 100) : 0;

dv.paragraph(`**Days Tracked:** ${daysTracked}`);
dv.paragraph(`**Average XP:** ${avgXP}/day`);
dv.paragraph(`**Perfect Days (200+ XP):** ${perfectDays} (${consistencyScore}%)`);
dv.paragraph(`**Good Days (150+ XP):** ${goodDays}`);
dv.paragraph("");

// Motivation message
if (avgXP >= 200) {
  dv.paragraph("🔥 **INCREDIBLE!** You're crushing your goals!");
} else if (avgXP >= 150) {
  dv.paragraph("💪 **STRONG!** You're making great progress!");
} else if (avgXP >= 100) {
  dv.paragraph("✨ **GOOD START!** Keep building momentum!");
} else {
  dv.paragraph("🌱 **BEGINNING!** Every journey starts somewhere!");
}
```

---

**[[Dashboard|← Dashboard]]** | **[[Token Shop|Token Shop]]** | **[[XP Guide|XP Guide]]**

---

_The tablet is closer than you think! Keep tracking! 🎯✨_
