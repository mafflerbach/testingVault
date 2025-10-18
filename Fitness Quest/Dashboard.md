---
type: fitness-dashboard
updated: 2025-10-15
tags:
  - fitness
  - dashboard
---

# 🎮 FITNESS QUEST - DASHBOARD

> "Every step counts. Every choice matters. Every day is progress."

**[[Fitness Quest/START HERE|⭐ New? Start Here!]]** | **[[Fitness Quest/Quick Start Guide|⚡ Quick Start]]**

---

## 🎯 HOW THE REWARD SYSTEM WORKS

**Two Currencies - Both Required!**

1. **XP (Experience Points)** 📊
   - Earned DAILY from habits, fitness, nutrition
   - Unlocks PERMISSION to buy rewards
   - Example: 5,000 XP = Can buy Smart Pen

2. **Tokens 🎫**
   - Earned from ACHIEVEMENTS (one-time unlocks)
   - PROGRESS CHECKPOINTS (NOT consumed!)
   - Prove you're achieving variety, not just grinding
   - Example: Achievements give you 1-10 tokens each
   - Use remaining tokens for treats anytime!

**You need BOTH to claim big rewards!**
- XP milestone = Permission unlocked ✅
- Token threshold = Proves achievement variety 🎯
- Tokens stay with you = Use for treats! 🎁
- **[[Token Shop|🏪 Visit Token Shop]]** to see all rewards!

---

## 📊 LIVE STATUS - AUTO-CALCULATED

```dataviewjs
// Get all habit logs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date, 'desc');

if (logs.length === 0) {
  dv.paragraph("**🚀 Ready to start!** Create your first daily log!");
  dv.paragraph("[[Fitness Quest/Quick Start Guide|→ Quick Start Guide]]");
} else {
  // Calculate total XP - need to convert to array first!
  const logsArray = logs.array();
  const totalXP = logsArray
    .map(p => p["total-xp"] || 0)
    .reduce((a, b) => a + b, 0);

  // Calculate level - 10 levels with linear progression to 36,000 XP
  let level = 1;
  let xpForNextLevel = 3600;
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
      xpForNextLevel = levelThresholds[i + 1] || 36000;
    }
  }

  const xpInCurrentLevel = totalXP - (levelThresholds[level - 1] || 0);
  const xpNeededForNext = xpForNextLevel - (levelThresholds[level - 1] || 0);
  const progressPercent = Math.min(100, Math.floor((xpInCurrentLevel / xpNeededForNext) * 100));
  const progressBar = "█".repeat(Math.floor(progressPercent / 5)) + "░".repeat(20 - Math.floor(progressPercent / 5));

  // Display Level
  dv.header(2, `🎮 LEVEL ${level}: ${levelTitles[level - 1]}`);
  dv.paragraph("```");
  dv.paragraph(`${progressBar} ${progressPercent}%`);
  dv.paragraph(`${xpInCurrentLevel.toLocaleString()}/${xpNeededForNext.toLocaleString()} XP to next level`);
  dv.paragraph("```");
  dv.paragraph("");
  dv.paragraph(`**Total XP Earned:** ${totalXP.toLocaleString()}`);

  if (level < 11) {
    dv.paragraph(`**Next Level:** Level ${level + 1} - ${levelTitles[level]} (${xpForNextLevel.toLocaleString()} XP)`);
  } else {
    dv.paragraph(`**🎉 MAX LEVEL! TABLET UNLOCKED! 🎉**`);
  }
}
```

---

## 🔥 STREAKS & MOMENTUM

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date, 'desc');

if (logs.length === 0) {
  dv.paragraph("**Start tracking to build streaks!**");
} else {
  // Calculate current streak
  let currentStreak = 0;
  let longestStreak = 0;
  let tempStreak = 0;
  let lastDate = null;

  for (const log of logs.array()) {
    const logDate = dv.date(log.date);
    if (!logDate) continue;
    
    if (!lastDate) {
      const today = dv.date('today');
      const yesterday = today.minus({ days: 1 });
      if (logDate.equals(today) || logDate.equals(yesterday)) {
        currentStreak = 1;
        tempStreak = 1;
      }
    } else {
      const diffDays = Math.floor((lastDate - logDate) / (1000 * 60 * 60 * 24));
      if (diffDays === 1) {
        currentStreak++;
        tempStreak++;
      } else {
        if (tempStreak > longestStreak) {
          longestStreak = tempStreak;
        }
        tempStreak = 1;
      }
    }
    
    if (tempStreak > longestStreak) {
      longestStreak = tempStreak;
    }
    
    lastDate = logDate;
  }

  // Workout streak - convert to array!
  const workoutDays = logs.array().filter(p => p.workout && p.workout !== "none").length;
  
  // Protein streak
  const proteinDays = logs.array().filter(p => p.protein >= 80).length;
  
  // Water streak
  const waterDays = logs.array().filter(p => p["water-ml"] >= 2000).length;

  // Display
  const fireEmoji = currentStreak > 0 ? "🔥".repeat(Math.min(currentStreak, 5)) : "";
  dv.header(3, `🔥 Tracking Streak: ${currentStreak} days ${fireEmoji}`);
  dv.paragraph(`**Longest Ever:** ${longestStreak} days`);
  dv.paragraph("");
  dv.paragraph(`**Days with Workout:** ${workoutDays} 💪`);
  dv.paragraph(`**Days with 80g+ Protein:** ${proteinDays} 🥚`);
  dv.paragraph(`**Days with 2L+ Water:** ${waterDays} 💧`);
  
  // Next milestone
  const nextMilestone = currentStreak < 3 ? `3 days (+50 XP!)` :
                        currentStreak < 7 ? `7 days (+100 XP!)` :
                        currentStreak < 14 ? `14 days (+200 XP!)` :
                        currentStreak < 30 ? `30 days (+500 XP!)` :
                        `LEGENDARY! Keep going!`;
  
  dv.paragraph("");
  dv.paragraph(`**Next Milestone:** ${nextMilestone}`);
}
```

---

## 🎫 REWARD TOKENS - PROGRESS CHECKPOINTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to earn tokens!**");
} else {
  const logsArray = logs.array();

  // Calculate all tokens from achievements
  let totalTokens = 0;
  let achievementsUnlocked = 0;

  // Steps achievements
  const maxSteps = Math.max(0, ...logsArray.map(p => p.steps || 0));
  if (maxSteps >= 5000) { totalTokens += 1; achievementsUnlocked++; }
  if (maxSteps >= 10000) { totalTokens += 1; achievementsUnlocked++; }
  if (maxSteps >= 15000) { totalTokens += 2; achievementsUnlocked++; }
  if (maxSteps >= 20000) { totalTokens += 3; achievementsUnlocked++; }

  // Workout achievements
  const totalWorkouts = logsArray.filter(p => p.workout && p.workout !== "none").length;
  if (totalWorkouts >= 1) { totalTokens += 1; achievementsUnlocked++; }
  if (totalWorkouts >= 10) { totalTokens += 2; achievementsUnlocked++; }
  if (totalWorkouts >= 25) { totalTokens += 3; achievementsUnlocked++; }
  if (totalWorkouts >= 50) { totalTokens += 5; achievementsUnlocked++; }

  // Protein achievements
  const maxProtein = Math.max(0, ...logsArray.map(p => p.protein || 0));
  const days100g = logsArray.filter(p => p.protein >= 100).length;
  if (maxProtein >= 100) { totalTokens += 1; achievementsUnlocked++; }
  if (days100g >= 7) { totalTokens += 3; achievementsUnlocked++; }
  if (days100g >= 30) { totalTokens += 5; achievementsUnlocked++; }

  // Tracking achievements
  const totalDays = logs.length;
  if (totalDays >= 3) { totalTokens += 1; achievementsUnlocked++; }
  if (totalDays >= 7) { totalTokens += 2; achievementsUnlocked++; }
  if (totalDays >= 30) { totalTokens += 5; achievementsUnlocked++; }
  if (totalDays >= 100) { totalTokens += 5; achievementsUnlocked++; }

  // Weight achievements
  const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
  if (logsWithWeight.length >= 2) {
    const weightLost = logsWithWeight.array()[0].weight - logsWithWeight.array()[logsWithWeight.length - 1].weight;
    if (weightLost >= 1) { totalTokens += 1; achievementsUnlocked++; }
    if (weightLost >= 5) { totalTokens += 3; achievementsUnlocked++; }
  }

  // Routine achievements
  const perfectMornings = logsArray.filter(p => p["morning-routine"] === true).length;
  const perfectEvenings = logsArray.filter(p => p["evening-routine"] === true).length;
  if (perfectMornings >= 7) { totalTokens += 2; achievementsUnlocked++; }
  if (perfectEvenings >= 7) { totalTokens += 2; achievementsUnlocked++; }

  // XP milestone achievements (reward thresholds)
  const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);
  if (totalXP >= 7200) { totalTokens += 2; achievementsUnlocked++; }   // Level 3
  if (totalXP >= 14400) { totalTokens += 3; achievementsUnlocked++; }  // Level 5
  if (totalXP >= 21600) { totalTokens += 5; achievementsUnlocked++; }  // Level 7
  if (totalXP >= 5000) { totalTokens += 5; achievementsUnlocked++; }   // Smart Pen milestone
  if (totalXP >= 11500) { totalTokens += 5; achievementsUnlocked++; }  // Keyboard milestone
  if (totalXP >= 36000) { totalTokens += 10; achievementsUnlocked++; } // Tablet milestone

  dv.header(2, `💰 TOKENS: ${totalTokens} 🎫`);
  dv.paragraph(`**Achievements Unlocked:** ${achievementsUnlocked}/80`);
  dv.paragraph("");
  dv.paragraph("**Tokens are checkpoints, not currency!** They prove achievement variety for big rewards and can be used anytime for treats!");
  dv.paragraph("**[[Achievements|→ View All Achievements & Earn More Tokens]]**");
}
```

---

## 📱 XIAOMI PAD 7 PRO - XP PROGRESS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

const totalXP = logs.length > 0 ?
  logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

const milestones = [
  { name: "🖊️ Xiaomi Smart Pen", xp: 5000, cost: "~97€", emoji: "🖊️" },
  { name: "⌨️ Keyboard Budget", xp: 11500, cost: "120€ budget", emoji: "⌨️" },
  { name: "📲 XIAOMI PAD 7 PRO", xp: 36000, cost: "~429€", emoji: "🎉" }
];

dv.header(2, "🎯 MEGA GOAL: ~645€ TABLET SETUP");
dv.paragraph("");
dv.paragraph("**XP unlocks permission to buy! (~6 months of dedication)**");
dv.paragraph("");

for (const milestone of milestones) {
  const progress = Math.min(100, Math.floor((totalXP / milestone.xp) * 100));
  const bar = "█".repeat(Math.floor(progress / 5)) + "░".repeat(20 - Math.floor(progress / 5));
  const unlocked = totalXP >= milestone.xp;
  const status = unlocked ? `✅ UNLOCKED! ${milestone.emoji}` : `${totalXP}/${milestone.xp} XP (${progress}%)`;
  
  dv.header(4, `${milestone.name} - ${milestone.cost}`);
  dv.paragraph("```");
  dv.paragraph(`${bar}`);
  dv.paragraph(`${status}`);
  dv.paragraph("```");
  
  if (unlocked && milestone.xp === 5000) {
    dv.paragraph("**🎉 Reward ready to claim! Buy the Smart Pen!**");
  } else if (unlocked && milestone.xp === 11500) {
    dv.paragraph("**🎉 Reward ready! Get the Keyboard Case!**");
  } else if (unlocked && milestone.xp === 36000) {
    dv.paragraph("**🎉🎉🎉 TABLET TIME! GO BUY IT! 🎉🎉🎉**");
  }
  dv.paragraph("");
}

// Days until milestones
if (totalXP < 36000 && logs.length >= 7) {
  const last7Days = logs.array().slice(0, 7);
  const avgXP = Math.floor(last7Days.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) / 7);

  if (avgXP > 0) {
    const nextMilestone = totalXP < 5000 ? 5000 : totalXP < 11500 ? 11500 : 36000;
    const xpNeeded = nextMilestone - totalXP;
    const daysToGo = Math.ceil(xpNeeded / avgXP);

    dv.header(4, "📅 At Current Pace:");
    dv.paragraph(`**Average XP/day:** ${avgXP}`);
    dv.paragraph(`**Days to next milestone:** ~${daysToGo} days`);
    dv.paragraph(`**Expected date:** ${dv.date('today').plus({ days: daysToGo }).toFormat('yyyy-MM-dd')}`);
  }
}
```

---

## 📈 THIS WEEK

```dataviewjs
const today = dv.date('today');
const weekStart = today.minus({ days: today.weekday });

const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= weekStart);

const weeklyXP = logs.length > 0 ?
  logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

const daysTracked = logs.length;

// Weekly goals - convert to array!
const logsArray = logs.array();
const days8kSteps = logsArray.filter(p => p.steps >= 8000).length;
const workoutDays = logsArray.filter(p => p.workout && p.workout !== "none").length;
const proteinGoalDays = logsArray.filter(p => p.protein >= 80).length;

dv.header(3, `📊 Week Summary`);
dv.paragraph(`**Weekly XP:** ${weeklyXP}/250 XP`);
dv.paragraph(`**Days Tracked:** ${daysTracked}/7`);
dv.paragraph("");

dv.header(4, "Weekly Goals:");
dv.paragraph(`${days8kSteps >= 5 ? '✅' : '⬜'} 5 days with 8k+ steps (${days8kSteps}/5)`);
dv.paragraph(`${workoutDays >= 2 ? '✅' : '⬜'} 2x Training (${workoutDays}/2)`);
dv.paragraph(`${proteinGoalDays >= 5 ? '✅' : '⬜'} 5 days with 80g+ protein (${proteinGoalDays}/5)`);
dv.paragraph(`${daysTracked >= 7 ? '✅' : '⬜'} Track every day (${daysTracked}/7)`);

// Reward status
const rewardTier = weeklyXP >= 450 ? "🥇 GOLD - Massage/Shopping 100€" :
                   weeklyXP >= 350 ? "🥈 SILVER - Restaurant/Shopping 50€" :
                   weeklyXP >= 250 ? "🥉 BRONZE - Sauna/Café/Gaming" :
                   "🔒 Not yet - keep going!";

dv.paragraph("");
dv.paragraph(`**Weekly Reward:** ${rewardTier}`);
```

---

## 📊 RECENT ACTIVITY

```dataview
TABLE WITHOUT ID
  ("[[" + file.name + "|" + dateformat(date, "MM-dd") + "]]") as "Date",
  steps as "Steps",
  workout as "Workout",
  protein + "g" as "Protein",
  ("💧 " + water-ml + "ml") as "Water",
  total-xp as "XP"
FROM "Fitness Quest/Daily Logs"
WHERE type = "daily-habits"
SORT date DESC
LIMIT 7
```

---

## 🏆 QUICK ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to unlock achievements!**");
} else {
  let unlocked = 0;
  const achievements = [];
  
  // Convert to array for map operations
  const logsArray = logs.array();
  
  // Steps
  const maxSteps = Math.max(0, ...logsArray.map(p => p.steps || 0));
  if (maxSteps >= 5000) { unlocked++; achievements.push("🚶 First Steps (5k)"); }
  if (maxSteps >= 10000) { unlocked++; achievements.push("🚶 Walker (10k)"); }
  if (maxSteps >= 15000) { unlocked++; achievements.push("🏃 Marathon Prep (15k)"); }
  
  // Protein
  const maxProtein = Math.max(0, ...logsArray.map(p => p.protein || 0));
  if (maxProtein >= 80) { unlocked++; achievements.push("🥚 Protein Pro (80g+)"); }
  if (maxProtein >= 100) { unlocked++; achievements.push("🥚 Protein Hunter (100g+)"); }
  
  // Workouts
  const totalWorkouts = logsArray.filter(p => p.workout && p.workout !== "none").length;
  if (totalWorkouts >= 1) { unlocked++; achievements.push("🥋 Ju Jutsu Newbie"); }
  if (totalWorkouts >= 10) { unlocked++; achievements.push("💪 Dedicated Fighter (10)"); }
  
  // Tracking
  if (logs.length >= 3) { unlocked++; achievements.push("📝 Committed Tracker (3)"); }
  if (logs.length >= 7) { unlocked++; achievements.push("📅 Week Warrior (7)"); }
  if (logs.length >= 30) { unlocked++; achievements.push("🗓️ Month Master (30)"); }
  
  // Weight
  const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
  if (logsWithWeight.length >= 2) {
    const weightLost = logsWithWeight.array()[0].weight - logsWithWeight.array()[logsWithWeight.length - 1].weight;
    if (weightLost >= 1) { unlocked++; achievements.push("⚖️ First Victory (-1kg)"); }
    if (weightLost >= 5) { unlocked++; achievements.push("⚖️ Milestone (-5kg)"); }
  }
  
  dv.header(3, `🏆 Achievements: ${unlocked}/80`);
  
  const progressPercent = Math.floor((unlocked / 80) * 100);
  const progressBar = "█".repeat(Math.floor(progressPercent / 5)) + "░".repeat(20 - Math.floor(progressPercent / 5));
  
  dv.paragraph("```");
  dv.paragraph(`${progressBar} ${progressPercent}%`);
  dv.paragraph("```");
  
  if (achievements.length > 0) {
    dv.paragraph("");
    dv.paragraph("**Latest Unlocked:**");
    for (const ach of achievements.slice(-5)) {
      dv.paragraph(`✅ ${ach}`);
    }
  }
  
  dv.paragraph("");
  dv.paragraph("**[[Achievements|→ View All 80 Achievements]]**");
}
```

---

## 📊 STATS SNAPSHOT

```dataviewjs
const thisMonth = dv.date('today').startOf('month');
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");
const monthLogs = logs.where(p => p.date >= thisMonth);

if (logs.length === 0) {
  dv.paragraph("**No data yet - start tracking!**");
} else {
  // Weight
  const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
  const startWeight = logsWithWeight.length > 0 ? logsWithWeight.array()[0].weight : 0;
  const currentWeight = logsWithWeight.length > 0 ? logsWithWeight.array()[logsWithWeight.length - 1].weight : 0;
  const weightLost = startWeight > 0 ? (startWeight - currentWeight).toFixed(1) : 0;
  
  // This Month - convert to array!
  const monthArray = monthLogs.array();
  const totalXP = monthLogs.length > 0 ?
    monthArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;
  const workouts = monthArray.filter(p => p.workout && p.workout !== "none").length;
  const avgSteps = monthLogs.length > 0 ?
    Math.floor(monthArray.map(p => p.steps || 0).reduce((a, b) => a + b, 0) / monthLogs.length) : 0;
  const avgProtein = monthLogs.length > 0 ?
    Math.floor(monthArray.map(p => p.protein || 0).reduce((a, b) => a + b, 0) / monthLogs.length) : 0;
  
  dv.header(3, "⚖️ Weight Progress");
  if (startWeight > 0) {
    dv.paragraph(`**Start:** ${startWeight} kg → **Now:** ${currentWeight} kg`);
    dv.paragraph(`**Lost:** ${weightLost} kg ${weightLost > 0 ? '📉' : ''}`);
  } else {
    dv.paragraph("**Start tracking weight!**");
  }
  
  dv.paragraph("");
  dv.header(3, "📊 This Month");
  dv.paragraph(`**XP Earned:** ${totalXP}`);
  dv.paragraph(`**Workouts:** ${workouts}`);
  dv.paragraph(`**Avg Steps:** ${avgSteps.toLocaleString()}/day`);
  dv.paragraph(`**Avg Protein:** ${avgProtein}g/day`);
  dv.paragraph(`**Days Tracked:** ${monthLogs.length}`);
}
```

---

## 🎯 QUICK ACTIONS

### 📝 Daily Tracking
**[[Daily Habits Complete 2.base#🧮 XP (Computed)|🎮 Open Base View]]** - Track today & see auto-calculated XP!

### 💰 Rewards & Progress
- **[[Token Shop|🏪 Token Shop]]** - See rewards & your token balance
- **[[Progress Tracker|📈 Progress Tracker]]** - Weight graphs & fitness stats
- **[[Achievements|🏆 All Achievements]]** - Track 80 achievements & earn tokens

### 📊 Analysis
- **[[Weekly Review Template|📅 Weekly Review]]** - Sunday routine

### 📚 Guides & Help
- **[[START HERE|⭐ Complete Setup]]** - Full system guide
- **[[Quick Start Guide|⚡ Quick Start]]** - 10-minute start
- **[[XP Guide|❓ XP Values]]** - All XP reference & token explanation
- **[[Daily Habits & Quests|🌟 All Habits]]** - Complete habit list

---

## 💡 MOTIVATION CORNER

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("_\"The journey of a thousand miles begins with a single step.\"_");
  dv.paragraph("");
  dv.paragraph("**Your transformation starts today!** 🚀");
} else {
  const logsArray = logs.array();
  const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);
  const daysTracked = logs.length;
  const avgXP = Math.floor(totalXP / daysTracked);
  
  // Motivational messages based on progress
  if (totalXP >= 36000) {
    dv.paragraph("_**YOU DID IT! TABLET UNLOCKED!**_");
    dv.paragraph("**🎉 LEGENDARY STATUS ACHIEVED! 🎉**");
  } else if (totalXP >= 25000) {
    dv.paragraph("_\"Almost there! The finish line is in sight!\"_");
    dv.paragraph("**You're in the final stretch! Keep pushing!** 💪");
  } else if (totalXP >= 18000) {
    dv.paragraph("_\"Halfway to your goal - you're crushing it!\"_");
    dv.paragraph("**Keep this momentum going!** 🔥");
  } else if (daysTracked >= 7) {
    dv.paragraph("_\"A week of tracking - habits are forming!\"_");
    dv.paragraph("**Consistency is key - you're building something great!** ✨");
  } else {
    dv.paragraph("_\"Every day is progress. Every choice matters.\"_");
    dv.paragraph("**You're on the right path!** 🌟");
  }
  
  dv.paragraph("");
  dv.paragraph(`**${daysTracked} days tracked • ${avgXP} avg XP/day • ${totalXP.toLocaleString()} total XP**`);
}
```

---

**Last Updated:** Auto-calculated in real-time! ✨  
**System Status:** All stats update automatically from Base! 🔥

