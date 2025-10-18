---
type: fitness-progress
tags:
  - fitness
  - progress
  - tracking
  - weight-loss
updated: 2025-10-14
---

# 📈 PROGRESS TRACKER

> Track your transformation! 💪

---

## ⚖️ AUTO-CALCULATED WEIGHT PROGRESS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date);

if (logs.length === 0) {
  dv.paragraph("**No weight data yet!**");
  dv.paragraph("Start tracking weight in your daily logs.");
} else {
  const startWeight = logs.first().weight;
  const currentWeight = logs.last().weight;
  const goalWeight = 65; // Update your goal!
  const totalToLose = startWeight - goalWeight;
  const weightLost = startWeight - currentWeight;
  const progressPercent = Math.floor((weightLost / totalToLose) * 100);
  const progressBar = "█".repeat(Math.floor(progressPercent / 5)) + "░".repeat(20 - Math.floor(progressPercent / 5));
  
  dv.header(3, "Current Stats");
  dv.paragraph(`**Date Started:** ${logs.first().date}`);
  dv.paragraph(`**Starting Weight:** ${startWeight} kg`);
  dv.paragraph(`**Current Weight:** ${currentWeight} kg`);
  dv.paragraph(`**Goal Weight:** ${goalWeight} kg`);
  dv.paragraph(`**Weight Lost:** ${weightLost.toFixed(1)} kg 📉`);
  dv.paragraph(`**Still to Lose:** ${(currentWeight - goalWeight).toFixed(1)} kg`);
  dv.paragraph("");
  dv.paragraph("```");
  dv.paragraph(`Goal Progress: ${progressBar} ${progressPercent}%`);
  dv.paragraph("```");
  dv.paragraph("");
  dv.paragraph("_Weight loss is just one part of your fitness journey! Check [[Token Shop]] for all your rewards!_");
}
```

---

## 📊 WEIGHT GRAPH (Last 30 Days)

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date);

if (logs.length < 2) {
  dv.paragraph("**Need at least 2 weight entries to show graph!**");
} else {
  dv.header(4, "📈 Weight Trend");
  
  // Get last 30 days or all if less
  const recentLogs = logs.array().slice(-30);
  
  // Find min/max for scaling
  const weights = recentLogs.map(p => p.weight);
  const minWeight = Math.min(...weights);
  const maxWeight = Math.max(...weights);
  const range = maxWeight - minWeight || 1;
  const scale = 15 / range; // 15 rows for chart
  
  // Create ASCII chart
  for (const log of recentLogs) {
    const weight = log.weight;
    const bars = Math.floor((weight - minWeight) * scale);
    const chart = " ".repeat(15 - bars) + "█".repeat(bars);
    const dateStr = dv.date(log.date).toFormat("MM-dd");
    dv.paragraph(`${dateStr}: ${chart} ${weight} kg`);
  }
  
  dv.paragraph("");
  dv.paragraph(`📊 Range: ${minWeight} - ${maxWeight} kg`);
}
```

---

## 📅 WEIGHT LOG TABLE

```dataview
TABLE WITHOUT ID
  date as "Date",
  weight + " kg" as "Weight"
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits" AND weight AND weight > 0
SORT date DESC
LIMIT 20
```

---

## 💪 FITNESS PROGRESS (AUTO-CALCULATED)

```dataviewjs
const allLogs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date);

const thisMonth = dv.date('today').startOf('month');
const monthLogs = allLogs.where(p => p.date >= thisMonth);

// Ju Jutsu Training
const totalTrainings = allLogs.filter(p => p.workout && p.workout !== "none").length;
const monthTrainings = monthLogs.filter(p => p.workout && p.workout !== "none").length;

// Steps
const monthSteps = monthLogs.map(p => p.steps || 0).array();
const avgSteps = monthSteps.length > 0 ?
  Math.floor(monthSteps.reduce((a, b) => a + b, 0) / monthSteps.length) : 0;
const bestSteps = Math.max(...allLogs.map(p => p.steps || 0).array());

// Last 30 days
const last30Days = dv.date('today').minus({ days: 30 });
const recent30 = allLogs.where(p => p.date >= last30Days);
const avg30Steps = recent30.length > 0 ?
  Math.floor(recent30.map(p => p.steps || 0).array().reduce((a, b) => a + b, 0) / recent30.length) : 0;

dv.header(3, "🥋 Ju Jutsu Training");
dv.paragraph(`**Total Trainings:** ${totalTrainings}`);
dv.paragraph(`**This Month:** ${monthTrainings}`);
dv.paragraph("");

dv.header(3, "🚶 Steps Progress");
dv.paragraph(`**Average Steps/Day (This Month):** ${avgSteps.toLocaleString()}`);
dv.paragraph(`**30-Day Average:** ${avg30Steps.toLocaleString()}`);
dv.paragraph(`**Best Day Ever:** ${bestSteps.toLocaleString()} steps`);
dv.paragraph("");

dv.header(3, "💪 Workout Stats");
dv.paragraph(`**Total Workouts:** ${totalTrainings}`);
dv.paragraph(`**This Month:** ${monthTrainings}`);

// Show workout type breakdown
const workoutTypes = {};
for (const log of allLogs.array()) {
  if (log.workout && log.workout !== "none") {
    workoutTypes[log.workout] = (workoutTypes[log.workout] || 0) + 1;
  }
}

if (Object.keys(workoutTypes).length > 0) {
  dv.paragraph("");
  dv.paragraph("**Workout Breakdown:**");
  for (const [type, count] of Object.entries(workoutTypes)) {
    dv.paragraph(`- ${type}: ${count}x`);
  }
}
```

---

## 🍽️ NUTRITION PROGRESS (AUTO-CALCULATED)

```dataviewjs
const allLogs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

const thisMonth = dv.date('today').startOf('month');
const monthLogs = allLogs.where(p => p.date >= thisMonth);

// Protein tracking
const days100g = allLogs.filter(p => p.protein >= 100).length;
const days80g = allLogs.filter(p => p.protein >= 80 && p.protein < 100).length;

const avgProtein = monthLogs.length > 0 ?
  Math.floor(monthLogs.map(p => p.protein || 0).array().reduce((a, b) => a + b, 0) / monthLogs.length) : 0;

const bestProtein = Math.max(...allLogs.map(p => p.protein || 0).array());

// Calorie tracking
const daysInRange = monthLogs.filter(p => p.calories >= 1000 && p.calories <= 1500).length;
const avgCalories = monthLogs.length > 0 ?
  Math.floor(monthLogs.map(p => p.calories || 0).array().reduce((a, b) => a + b, 0) / monthLogs.length) : 0;

dv.header(3, "🥚 Protein Tracking");
dv.paragraph(`**Days with 100g+:** ${days100g}`);
dv.paragraph(`**Days with 80-99g:** ${days80g}`);
dv.paragraph(`**Average Protein/Day (This Month):** ${avgProtein}g`);
dv.paragraph(`**Best Day:** ${bestProtein}g protein`);
dv.paragraph("");

dv.header(3, "🥗 Calorie Tracking");
dv.paragraph(`**Days in Range (1000-1500):** ${daysInRange}`);
dv.paragraph(`**Average Calories/Day (This Month):** ${avgCalories} kcal`);
```

---

## 📊 STEPS CHART (Last 30 Days)

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date)
  .array()
  .slice(-30);

if (logs.length === 0) {
  dv.paragraph("**No data yet!**");
} else {
  dv.header(4, "🚶 Daily Steps (Last 30 Days)");
  
  const maxSteps = Math.max(...logs.map(p => p.steps || 0));
  const scale = maxSteps > 0 ? 20 / maxSteps : 1;
  
  for (const log of logs) {
    const steps = log.steps || 0;
    const bars = Math.floor(steps * scale);
    const chart = "█".repeat(bars) + "░".repeat(20 - bars);
    const dateStr = dv.date(log.date).toFormat("MM-dd");
    const goal = steps >= 10000 ? "✅" : steps >= 8000 ? "🟡" : "⚪";
    dv.paragraph(`${dateStr}: ${chart} ${steps.toLocaleString()} ${goal}`);
  }
  
  dv.paragraph("");
  dv.paragraph("✅ 10k+ | 🟡 8k+ | ⚪ <8k");
}
```

---

## 🎫 REWARD TOKENS EARNED

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to earn tokens!**");
} else {
  const logsArray = logs.array();

  // Calculate all tokens from achievements
  let totalTokens = 0;

  // Steps achievements
  const maxSteps = Math.max(0, ...logsArray.map(p => p.steps || 0));
  if (maxSteps >= 5000) totalTokens += 1;
  if (maxSteps >= 10000) totalTokens += 1;
  if (maxSteps >= 15000) totalTokens += 2;
  if (maxSteps >= 20000) totalTokens += 3;

  // Workout achievements
  const totalWorkouts = logsArray.filter(p => p.workout && p.workout !== "none").length;
  if (totalWorkouts >= 1) totalTokens += 1;
  if (totalWorkouts >= 10) totalTokens += 2;
  if (totalWorkouts >= 25) totalTokens += 3;
  if (totalWorkouts >= 50) totalTokens += 5;

  // Protein achievements
  const maxProtein = Math.max(0, ...logsArray.map(p => p.protein || 0));
  const days100g = logsArray.filter(p => p.protein >= 100).length;
  if (maxProtein >= 100) totalTokens += 1;
  if (days100g >= 7) totalTokens += 3;
  if (days100g >= 30) totalTokens += 5;

  // Tracking achievements
  if (logs.length >= 3) totalTokens += 1;
  if (logs.length >= 7) totalTokens += 2;
  if (logs.length >= 30) totalTokens += 5;
  if (logs.length >= 100) totalTokens += 5;

  // Weight achievements
  const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
  if (logsWithWeight.length >= 2) {
    const weightLost = logsWithWeight.array()[0].weight - logsWithWeight.array()[logsWithWeight.length - 1].weight;
    if (weightLost >= 1) totalTokens += 1;
    if (weightLost >= 5) totalTokens += 3;
  }

  // Routine achievements
  const perfectMornings = logsArray.filter(p => p["morning-routine"] === true).length;
  const perfectEvenings = logsArray.filter(p => p["evening-routine"] === true).length;
  if (perfectMornings >= 7) totalTokens += 2;
  if (perfectEvenings >= 7) totalTokens += 2;

  // XP milestone achievements (reward thresholds)
  const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);
  if (totalXP >= 7200) totalTokens += 2;   // Level 3
  if (totalXP >= 14400) totalTokens += 3;  // Level 5
  if (totalXP >= 21600) totalTokens += 5;  // Level 7
  if (totalXP >= 5000) totalTokens += 5;   // Smart Pen milestone
  if (totalXP >= 11500) totalTokens += 5;  // Keyboard milestone
  if (totalXP >= 36000) totalTokens += 10; // Tablet milestone

  dv.header(3, `💰 Total Tokens: ${totalTokens} 🎫`);
  dv.paragraph("");
  dv.paragraph("**Tokens = Achievement Currency!**");
  dv.paragraph(`Earn more by unlocking achievements!`);
  dv.paragraph("");
  dv.paragraph("**XP Milestones for Rewards:**");
  dv.paragraph("- 5,000 XP = Smart Pen (~97€)");
  dv.paragraph("- 11,500 XP = Keyboard Budget (120€)");
  dv.paragraph("- 36,000 XP = XIAOMI PAD 7 PRO (~429€)");
  dv.paragraph("");
  dv.paragraph("**[[Token Shop|🏪 Visit Token Shop]]** for details & progress!");
}
```

---

## 🏆 ACHIEVEMENTS PROGRESS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

const totalXP = logs.map(p => p["total-xp"] || 0).array().reduce((a, b) => a + b, 0);

// Count achievements unlocked (based on milestones)
let achievementsCount = 0;

// Steps achievements
const maxSteps = Math.max(...logs.map(p => p.steps || 0).array());
if (maxSteps >= 5000) achievementsCount++;
if (maxSteps >= 8000) achievementsCount++;
if (maxSteps >= 10000) achievementsCount++;
if (maxSteps >= 12000) achievementsCount++;
if (maxSteps >= 15000) achievementsCount++;

// Protein achievements
const maxProtein = Math.max(...logs.map(p => p.protein || 0).array());
if (maxProtein >= 80) achievementsCount++;
if (maxProtein >= 100) achievementsCount++;
if (maxProtein >= 120) achievementsCount++;

// Workout achievements
const workouts = logs.filter(p => p.workout && p.workout !== "none").length;
if (workouts >= 1) achievementsCount++;
if (workouts >= 5) achievementsCount++;
if (workouts >= 10) achievementsCount++;

// Tracking achievements
if (logs.length >= 3) achievementsCount++;
if (logs.length >= 7) achievementsCount++;
if (logs.length >= 14) achievementsCount++;
if (logs.length >= 30) achievementsCount++;

dv.header(3, `🏆 Achievements: ${achievementsCount}/80`);

const progressPercent = Math.floor((achievementsCount / 80) * 100);
const progressBar = "█".repeat(Math.floor(progressPercent / 5)) + "░".repeat(20 - Math.floor(progressPercent / 5));

dv.paragraph("```");
dv.paragraph(`${progressBar} ${progressPercent}%`);
dv.paragraph("```");

dv.paragraph("");
dv.paragraph("**[[Achievements|→ View All Achievements]]**");
```

---

## 🎯 MILESTONES TRACKER

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

// Weight milestones
const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
const startWeight = logsWithWeight.length > 0 ? logsWithWeight.first().weight : 0;
const currentWeight = logsWithWeight.length > 0 ? logsWithWeight.last().weight : 0;
const weightLost = startWeight - currentWeight;

// XP milestones
const totalXP = logs.map(p => p["total-xp"] || 0).array().reduce((a, b) => a + b, 0);

// Workout milestones
const totalWorkouts = logs.filter(p => p.workout && p.workout !== "none").length;

// Steps milestones
const days10k = logs.filter(p => p.steps >= 10000).length;
const days15k = logs.filter(p => p.steps >= 15000).length;

// Protein milestones
const days100g = logs.filter(p => p.protein >= 100).length;

dv.header(3, "🏅 Weight Milestones");
dv.paragraph(`- [${weightLost >= 1 ? 'x' : ' '}] Lost 1 kg ${weightLost >= 1 ? '🎉' : ''}`);
dv.paragraph(`- [${weightLost >= 2 ? 'x' : ' '}] Lost 2 kg ${weightLost >= 2 ? '🎉' : ''}`);
dv.paragraph(`- [${weightLost >= 3 ? 'x' : ' '}] Lost 3 kg ${weightLost >= 3 ? '🎉' : ''}`);
dv.paragraph(`- [${weightLost >= 5 ? 'x' : ' '}] Lost 5 kg ${weightLost >= 5 ? '🏅' : ''}`);
dv.paragraph(`- [${weightLost >= 10 ? 'x' : ' '}] Lost 10 kg ${weightLost >= 10 ? '🌟' : ''}`);

dv.paragraph("");
dv.header(3, "💪 Fitness Milestones");
dv.paragraph(`- [${days10k >= 1 ? 'x' : ' '}] First 10k steps day`);
dv.paragraph(`- [${days15k >= 1 ? 'x' : ' '}] First 15k steps day`);
dv.paragraph(`- [${totalWorkouts >= 10 ? 'x' : ' '}] 10 Ju Jutsu trainings (${totalWorkouts}/10)`);
dv.paragraph(`- [${totalWorkouts >= 25 ? 'x' : ' '}] 25 Ju Jutsu trainings (${totalWorkouts}/25)`);

dv.paragraph("");
dv.header(3, "🍗 Nutrition Milestones");
dv.paragraph(`- [${days100g >= 1 ? 'x' : ' '}] First 100g protein day`);
dv.paragraph(`- [${days100g >= 7 ? 'x' : ' '}] 7 days with 100g+ (${days100g}/7)`);

dv.paragraph("");
dv.header(3, "🎮 Gamification Milestones");
dv.paragraph(`- [${totalXP >= 7200 ? 'x' : ' '}] Reached Level 3 (${totalXP.toLocaleString()}/7,200)`);
dv.paragraph(`- [${totalXP >= 14400 ? 'x' : ' '}] Reached Level 5 (${totalXP.toLocaleString()}/14,400)`);
dv.paragraph(`- [${totalXP >= 5000 ? 'x' : ' '}] 🖊️ Xiaomi Smart Pen (${totalXP.toLocaleString()}/5,000)`);
dv.paragraph(`- [${totalXP >= 11500 ? 'x' : ' '}] ⌨️ Keyboard Budget (${totalXP.toLocaleString()}/11,500)`);
dv.paragraph(`- [${totalXP >= 36000 ? 'x' : ' '}] 📲 XIAOMI PAD 7 PRO 🎯 (${totalXP.toLocaleString()}/36,000)`);
```

---

## 📅 THIS MONTH SUMMARY

```dataviewjs
const thisMonth = dv.date('today').startOf('month');
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= thisMonth);

const monthName = dv.date('today').toFormat('MMMM yyyy');

dv.header(3, `Month: ${monthName}`);

if (logs.length === 0) {
  dv.paragraph("**No data for this month yet!**");
} else {
  // Weight
  const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
  const startWeight = logsWithWeight.length > 0 ? logsWithWeight.first().weight : 0;
  const endWeight = logsWithWeight.length > 0 ? logsWithWeight.last().weight : 0;
  const weightChange = startWeight > 0 ? (endWeight - startWeight).toFixed(1) : 0;
  
  // Activity
  const totalXP = logs.map(p => p["total-xp"] || 0).array().reduce((a, b) => a + b, 0);
  const workouts = logs.filter(p => p.workout && p.workout !== "none").length;
  const avgSteps = Math.floor(logs.map(p => p.steps || 0).array().reduce((a, b) => a + b, 0) / logs.length);

  // Nutrition
  const daysGoals = logs.filter(p => p.calories >= 1300 && p.calories <= 1500 && p.protein >= 80).length;
  const avgProtein = Math.floor(logs.map(p => p.protein || 0).array().reduce((a, b) => a + b, 0) / logs.length);
  const avgCalories = Math.floor(logs.map(p => p.calories || 0).array().reduce((a, b) => a + b, 0) / logs.length);
  
  dv.paragraph("**⚖️ Weight:**");
  if (startWeight > 0) {
    dv.paragraph(`- Starting: ${startWeight} kg`);
    dv.paragraph(`- Current: ${endWeight} kg`);
    dv.paragraph(`- Change: ${weightChange} kg ${weightChange < 0 ? '📉' : '📈'}`);
  } else {
    dv.paragraph(`- No weight data`);
  }
  
  dv.paragraph("");
  dv.paragraph("**💪 Activity:**");
  dv.paragraph(`- Total XP: ${totalXP}`);
  dv.paragraph(`- Workouts: ${workouts}`);
  dv.paragraph(`- Avg Steps: ${avgSteps.toLocaleString()}`);
  dv.paragraph(`- Days Tracked: ${logs.length}`);
  
  dv.paragraph("");
  dv.paragraph("**🍽️ Nutrition:**");
  dv.paragraph(`- Days Hitting Goals: ${daysGoals}/${logs.length}`);
  dv.paragraph(`- Avg Protein: ${avgProtein}g`);
  dv.paragraph(`- Avg Calories: ${avgCalories} kcal`);
}
```

---

## 💭 REFLECTIONS

### What's Working Well:
_Manual entry - update as you notice patterns_

### What Needs Improvement:
_Manual entry_

### Lessons Learned:
_Manual entry_

### Next Focus:
_Manual entry_

---

## 📏 BODY MEASUREMENTS (Optional - Manual Entry)

Track monthly in table below:

| Date | Waist | Hips | Chest | Thighs | Arms | Notes |
|------|-------|------|-------|--------|------|-------|
| ___ | ___ cm | ___ cm | ___ cm | ___ cm | ___ cm | Starting |
|  |  |  |  |  |  |  |

---

**[[Dashboard|← Back to Dashboard]]**

---

_All stats above auto-calculate from your daily logs! Just keep tracking! 📊✨_
