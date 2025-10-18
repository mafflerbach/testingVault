# 📊 Dataview Queries - Quick Reference

> All the Dataview queries used in your Fitness Quest system!

**Updated:** 2025-10-14

---

## 🎯 What This Is

This file contains all the Dataview queries used throughout your system. Use this as a reference if you want to:
- Understand how the auto-calculations work
- Copy queries to create custom views
- Troubleshoot query issues
- Learn Dataview syntax

---

## 📚 Where Dataview is Used

1. **[[Dashboard]]** - Total XP, Level, Streaks, This Week stats
2. **[[Weekly Review Template]]** - Weekly summaries, charts, comparisons
3. **[[Progress Tracker]]** - Weight graphs, fitness stats, milestones
4. **[[Achievements]]** - Auto-tracking achievement progress

---

## 🔍 Basic Dataview Queries

### Show Last 7 Daily Logs

```dataview
TABLE steps, total-xp, weight
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits"
SORT date DESC
LIMIT 7
```

### Show This Week's Logs

```dataview
TABLE 
  steps as "Steps",
  workout as "Workout",
  protein + "g" as "Protein",
  total-xp as "XP"
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" 
  AND date >= date(today) - dur(7 days)
SORT date ASC
```

### Show High XP Days (200+)

```dataview
TABLE date, steps, workout, protein, total-xp
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" AND total-xp >= 200
SORT total-xp DESC
```

### Show Training Days

```dataview
TABLE date, workout, steps, total-xp
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" AND workout != "none"
SORT date DESC
```

---

## 🧮 Dataview JS Queries

### Calculate Total XP

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

const totalXP = logs
  .map(p => p["total-xp"] || 0)
  .reduce((a, b) => a + b, 0);

dv.header(3, `Total XP: ${totalXP}`);
```

### Calculate This Week's XP

```dataviewjs
const today = dv.date('today');
const weekStart = dv.date(today).minus({ days: today.weekday });

const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= weekStart);

const weeklyXP = logs
  .map(p => p["total-xp"] || 0)
  .reduce((a, b) => a + b, 0);

dv.paragraph(`**This Week:** ${weeklyXP} XP`);
```

### Calculate Level from XP

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

const totalXP = logs
  .map(p => p["total-xp"] || 0)
  .reduce((a, b) => a + b, 0);

// 10 levels with linear progression to 36,000 XP
let level = 1;
const levelThresholds = [0, 3600, 7200, 10800, 14400, 18000, 21600, 25200, 28800, 32400, 36000];
const levelTitles = [
  "🌱 Beginner",
  "💪 Motivated Fighter",
  "🔥 Committed Warrior",
  "⚔️ Dedicated Champion",
  "🏆 Elite Fighter",
  "👑 Master Warrior",
  "💎 Grand Master",
  "⚡ Legend",
  "🌟 Epic Legend",
  "🎯 ULTIMATE WARRIOR",
  "🎉 TABLET UNLOCKED!"
];

for (let i = 0; i < levelThresholds.length; i++) {
  if (totalXP >= levelThresholds[i]) {
    level = i + 1;
  }
}

dv.paragraph(`**Level ${level}:** ${levelTitles[level - 1]}`);
dv.paragraph(`**Total XP:** ${totalXP.toLocaleString()}`);
```

---

## 📈 Progress Tracking Queries

### Weight Loss Progress

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date);

if (logs.length >= 2) {
  const startWeight = logs.first().weight;
  const currentWeight = logs.last().weight;
  const weightLost = startWeight - currentWeight;
  
  dv.paragraph(`**Starting:** ${startWeight} kg`);
  dv.paragraph(`**Current:** ${currentWeight} kg`);
  dv.paragraph(`**Lost:** ${weightLost.toFixed(1)} kg`);
}
```

### Average Steps This Month

```dataviewjs
const thisMonth = dv.date('today').startOf('month');
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= thisMonth);

const avgSteps = logs.length > 0 ? 
  Math.floor(logs.map(p => p.steps || 0).reduce((a, b) => a + b, 0) / logs.length) : 0;

dv.paragraph(`**Average Steps/Day:** ${avgSteps.toLocaleString()}`);
```

### Workout Count

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

const totalWorkouts = logs.filter(p => p.workout && p.workout !== "none").length;

dv.paragraph(`**Total Workouts:** ${totalWorkouts}`);
```

---

## 🎨 ASCII Charts

### XP Bar Chart

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date)
  .array()
  .slice(-7); // Last 7 days

const maxXP = Math.max(...logs.map(p => p["total-xp"] || 0));
const scale = maxXP > 0 ? 20 / maxXP : 1;

for (const log of logs) {
  const xp = log["total-xp"] || 0;
  const bars = Math.floor(xp * scale);
  const chart = "█".repeat(bars) + "░".repeat(20 - bars);
  const dateStr = dv.date(log.date).toFormat("EEE");
  dv.paragraph(`${dateStr}: ${chart} ${xp} XP`);
}
```

### Weight Trend Chart

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date)
  .array()
  .slice(-30);

const weights = logs.map(p => p.weight);
const minWeight = Math.min(...weights);
const maxWeight = Math.max(...weights);
const range = maxWeight - minWeight || 1;
const scale = 15 / range;

for (const log of logs) {
  const weight = log.weight;
  const bars = Math.floor((weight - minWeight) * scale);
  const chart = " ".repeat(15 - bars) + "█".repeat(bars);
  const dateStr = dv.date(log.date).toFormat("MM-dd");
  dv.paragraph(`${dateStr}: ${chart} ${weight} kg`);
}
```

---

## 🏆 Achievement Tracking

### Count Achievements

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

let achievementsCount = 0;

// Steps
const maxSteps = Math.max(0, ...logs.map(p => p.steps || 0));
if (maxSteps >= 5000) achievementsCount++;
if (maxSteps >= 10000) achievementsCount++;
if (maxSteps >= 15000) achievementsCount++;

// Workouts
const totalWorkouts = logs.filter(p => p.workout && p.workout !== "none").length;
if (totalWorkouts >= 1) achievementsCount++;
if (totalWorkouts >= 10) achievementsCount++;
if (totalWorkouts >= 25) achievementsCount++;

// Protein
const maxProtein = Math.max(0, ...logs.map(p => p.protein || 0));
if (maxProtein >= 100) achievementsCount++;

// Tracking
if (logs.length >= 3) achievementsCount++;
if (logs.length >= 7) achievementsCount++;
if (logs.length >= 30) achievementsCount++;

dv.paragraph(`**Achievements Unlocked:** ${achievementsCount}/80`);
```

---

## 🔥 Streak Calculations

### Calculate Current Streak

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date, 'desc');

let currentStreak = 0;
let lastDate = null;

for (const log of logs.array()) {
  const logDate = dv.date(log.date);
  if (!logDate) continue;
  
  if (!lastDate) {
    const today = dv.date('today');
    const diffDays = Math.floor((today - logDate) / (1000 * 60 * 60 * 24));
    if (diffDays <= 1) {
      currentStreak = 1;
    }
  } else {
    const diffDays = Math.floor((lastDate - logDate) / (1000 * 60 * 60 * 24));
    if (diffDays === 1) {
      currentStreak++;
    } else {
      break;
    }
  }
  
  lastDate = logDate;
}

dv.paragraph(`**Current Streak:** ${currentStreak} days 🔥`);
```

---

## 📅 Time-Based Queries

### This Week

```dataviewjs
const today = dv.date('today');
const weekStart = dv.date(today).minus({ days: today.weekday }); // Monday

const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= weekStart);

dv.paragraph(`**Days this week:** ${logs.length}/7`);
```

### This Month

```dataviewjs
const thisMonth = dv.date('today').startOf('month');

const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= thisMonth);

dv.paragraph(`**Days this month:** ${logs.length}`);
```

### Last 30 Days

```dataviewjs
const last30 = dv.date('today').minus({ days: 30 });

const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= last30);

dv.paragraph(`**Last 30 days:** ${logs.length}`);
```

---

## 💡 Useful Filters

### Days with Perfect Routines

```dataview
TABLE date, morning-routine, evening-routine, total-xp
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" 
  AND morning-routine = true 
  AND evening-routine = true
SORT date DESC
```

### High Protein Days (100g+)

```dataview
TABLE date, protein + "g" as "Protein", total-xp
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" AND protein >= 100
SORT protein DESC
```

### Period Days

```dataview
TABLE date, mood, energy, total-xp
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" AND on-period = true
SORT date DESC
```

---

## 🔧 Troubleshooting

### No Results?

**Check:**
1. Folder path correct: `"Fitness Quest/Daily Logs"`
2. Property exists in frontmatter: `type: daily-habits`
3. Property name exact (case-sensitive): `total-xp` not `totalXP`
4. Date format correct: `date: 2025-10-14`

### Query Errors?

**Common issues:**
- Missing quotes around folder paths
- Typo in property names
- Wrong date format
- Missing parentheses in JS queries

### Values Not Calculating?

**Check:**
- Properties have values (not 0 or empty)
- Frontmatter formatted correctly
- Using correct field names from template

---

## 📚 Learn More

**Dataview Documentation:**
- https://blacksmithgu.github.io/obsidian-dataview/

**Key Concepts:**
- `dv.pages()` - Get pages matching criteria
- `.where()` - Filter results
- `.map()` - Transform data
- `.reduce()` - Aggregate values
- `.filter()` - More filtering
- `.sort()` - Sort results

---

**[[Dashboard|← Back to Dashboard]]**

_Master Dataview = Master your data! 📊✨_
