---
type: fitness-achievements
tags:
  - fitness
  - achievements
  - gamification
updated: 2025-10-14
---

# 🏆 ACHIEVEMENTS

> Collect them all! Each achievement = Reward Tokens 🎫

```dataviewjs
// Calculate total achievements unlocked
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

let unlockedCount = 0;
let totalTokens = 0;

if (logs.length === 0) {
  dv.header(2, "🚀 Start tracking to unlock achievements!");
  dv.paragraph("Create your first daily log to begin earning tokens!");
} else {
  // Convert to array first!
  const logsArray = logs.array();
  
  // Calculate achievements (this is a summary - detailed breakdown below)
  const maxSteps = Math.max(0, ...logsArray.map(p => p.steps || 0));
  const totalWorkouts = logsArray.filter(p => p.workout && p.workout !== "none").length;
  const maxProtein = Math.max(0, ...logsArray.map(p => p.protein || 0));
  const days100gProtein = logsArray.filter(p => p.protein >= 100).length;
  const totalDaysTracked = logs.length;
  const logsWithWeight = logs.where(p => p.weight && p.weight > 0).sort(p => p.date);
  const weightLost = logsWithWeight.length >= 2 ? 
    logsWithWeight.array()[0].weight - logsWithWeight.array()[logsWithWeight.length - 1].weight : 0;

  // Count some achievements
  if (maxSteps >= 5000) { unlockedCount++; totalTokens += 1; }
  if (maxSteps >= 10000) { unlockedCount++; totalTokens += 1; }
  if (maxSteps >= 15000) { unlockedCount++; totalTokens += 2; }
  if (maxSteps >= 20000) { unlockedCount++; totalTokens += 3; }

  if (totalWorkouts >= 1) { unlockedCount++; totalTokens += 1; }
  if (totalWorkouts >= 10) { unlockedCount++; totalTokens += 2; }
  if (totalWorkouts >= 25) { unlockedCount++; totalTokens += 3; }
  if (totalWorkouts >= 50) { unlockedCount++; totalTokens += 5; }

  if (maxProtein >= 100) { unlockedCount++; totalTokens += 1; }
  if (days100gProtein >= 7) { unlockedCount++; totalTokens += 3; }

  if (totalDaysTracked >= 3) { unlockedCount++; totalTokens += 1; }
  if (totalDaysTracked >= 7) { unlockedCount++; totalTokens += 2; }
  if (totalDaysTracked >= 30) { unlockedCount++; totalTokens += 5; }
  if (totalDaysTracked >= 100) { unlockedCount++; totalTokens += 5; }

  if (weightLost >= 1) { unlockedCount++; totalTokens += 1; }
  if (weightLost >= 5) { unlockedCount++; totalTokens += 3; }

  dv.header(2, `Total Unlocked: ${unlockedCount}/80`);
  dv.paragraph(`**Reward Tokens Earned:** ${totalTokens} 🎫`);
  dv.paragraph("");

  const progressPercent = Math.floor((unlockedCount / 80) * 100);
  const progressBar = "█".repeat(Math.floor(progressPercent / 5)) + "░".repeat(20 - Math.floor(progressPercent / 5));

  dv.paragraph("```");
  dv.paragraph(`Progress: ${progressBar} ${progressPercent}%`);
  dv.paragraph("```");
}
```

---

## 🚶 STEPS ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();
  
  const maxSteps = Math.max(0, ...logsArray.map(p => p.steps || 0));
  const days8k = logsArray.filter(p => p.steps >= 8000).length;
  const days10k = logsArray.filter(p => p.steps >= 10000).length;

  // Check consecutive days
  let maxConsecutive = 0;
  let tempConsecutive = 0;
  const sortedLogs = logs.sort(p => p.date, 'desc');
  let lastDate = null;

  for (const log of sortedLogs.array()) {
    const steps = log.steps || 0;
    const logDate = dv.date(log.date);
    
    if (steps >= 8000) {
      if (!lastDate) {
        tempConsecutive = 1;
      } else {
        const diffDays = Math.floor((lastDate - logDate) / (1000 * 60 * 60 * 24));
        if (diffDays === 1) {
          tempConsecutive++;
        } else {
          tempConsecutive = 1;
        }
      }
      if (tempConsecutive > maxConsecutive) {
        maxConsecutive = tempConsecutive;
      }
    }
    lastDate = logDate;
  }

  const achievements = [
    { name: "First Steps", desc: "5,000 steps in one day", tokens: 1, 
      unlocked: maxSteps >= 5000, progress: `${maxSteps.toLocaleString()}/5,000` },
    { name: "Walker", desc: "10,000 steps in one day", tokens: 1,
      unlocked: maxSteps >= 10000, progress: `${maxSteps.toLocaleString()}/10,000` },
    { name: "Marathon Prep", desc: "15,000 steps in one day", tokens: 2,
      unlocked: maxSteps >= 15000, progress: `${maxSteps.toLocaleString()}/15,000` },
    { name: "Step Master", desc: "20,000 steps in one day", tokens: 3,
      unlocked: maxSteps >= 20000, progress: `${maxSteps.toLocaleString()}/20,000` },
    { name: "Week Walker", desc: "7 days in a row with 8k+ steps", tokens: 2,
      unlocked: maxConsecutive >= 7, progress: `${maxConsecutive}/7 days` },
    { name: "Month Mover", desc: "30 days in a row with 8k+ steps", tokens: 5,
      unlocked: maxConsecutive >= 30, progress: `${maxConsecutive}/30 days` },
    { name: "Centurion", desc: "100 days total with 10k+ steps", tokens: 5,
      unlocked: days10k >= 100, progress: `${days10k}/100 days` },
  ];

  dv.header(3, "Basic & Consistency");
  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## 💪 WORKOUT ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();
  
  const totalWorkouts = logsArray.filter(p => p.workout && p.workout !== "none").length;

  // Count monthly workouts (current month)
  const thisMonth = dv.date('today').startOf('month');
  const monthWorkouts = logsArray.filter(p => p.date >= thisMonth && p.workout && p.workout !== "none").length;

  const achievements = [
    { name: "Ju Jutsu Newbie", desc: "Complete 1 training", tokens: 1,
      unlocked: totalWorkouts >= 1, progress: `${totalWorkouts}/1` },
    { name: "Dedicated Fighter", desc: "Complete 10 trainings", tokens: 2,
      unlocked: totalWorkouts >= 10, progress: `${totalWorkouts}/10` },
    { name: "Warrior Spirit", desc: "Complete 25 trainings", tokens: 3,
      unlocked: totalWorkouts >= 25, progress: `${totalWorkouts}/25` },
    { name: "Martial Arts Master", desc: "Complete 50 trainings", tokens: 5,
      unlocked: totalWorkouts >= 50, progress: `${totalWorkouts}/50` },
    { name: "Never Skip Leg Day", desc: "10 workouts in one month", tokens: 2,
      unlocked: monthWorkouts >= 10, progress: `${monthWorkouts}/10 this month` },
    { name: "Fitness Fanatic", desc: "20 workouts in one month", tokens: 3,
      unlocked: monthWorkouts >= 20, progress: `${monthWorkouts}/20 this month` },
  ];

  dv.header(3, "Training & Consistency");
  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## 🍗 NUTRITION ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();
  
  const maxProtein = Math.max(0, ...logsArray.map(p => p.protein || 0));
  const days100g = logsArray.filter(p => p.protein >= 100).length;
  const days80g = logsArray.filter(p => p.protein >= 80).length;

  // Check calorie streaks
  const daysInRange = logsArray.filter(p => p.calories >= 1300 && p.calories <= 1500).length;

  // Check water
  const days2L = logsArray.filter(p => p["water-ml"] >= 2000).length;

  const achievements = [
    { name: "Protein Hunter", desc: "100g protein in one day", tokens: 1,
      unlocked: maxProtein >= 100, progress: `${maxProtein}g/100g` },
    { name: "Protein Master", desc: "100g protein 7 days", tokens: 3,
      unlocked: days100g >= 7, progress: `${days100g}/7 days` },
    { name: "Gainz Guardian", desc: "100g protein 30 days", tokens: 5,
      unlocked: days100g >= 30, progress: `${days100g}/30 days` },
    { name: "Balanced", desc: "Hit calorie goal 7 days", tokens: 2,
      unlocked: daysInRange >= 7, progress: `${daysInRange}/7 days` },
    { name: "Consistency King", desc: "Hit calorie goal 30 days", tokens: 5,
      unlocked: daysInRange >= 30, progress: `${daysInRange}/30 days` },
    { name: "Hydration Hero", desc: "2L+ water for 30 days", tokens: 2,
      unlocked: days2L >= 30, progress: `${days2L}/30 days` },
  ];

  dv.header(3, "Protein, Calories & Hydration");
  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## ⚖️ WEIGHT LOSS ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date);

if (logs.length < 2) {
  dv.paragraph("**Need at least 2 weight entries to track achievements!**");
} else {
  const logsArray = logs.array();
  const startWeight = logsArray[0].weight;
  const currentWeight = logsArray[logsArray.length - 1].weight;
  const goalWeight = 65; // Update your goal!
  const totalToLose = startWeight - goalWeight;
  const weightLost = startWeight - currentWeight;
  const halfwayPoint = totalToLose / 2;

  const achievements = [
    { name: "First Victory", desc: "Lose 1kg", tokens: 1,
      unlocked: weightLost >= 1, progress: `${weightLost.toFixed(1)}kg/1kg` },
    { name: "Milestone Reached", desc: "Lose 5kg", tokens: 3,
      unlocked: weightLost >= 5, progress: `${weightLost.toFixed(1)}kg/5kg` },
    { name: "Halfway Hero", desc: "Reach halfway to goal", tokens: 5,
      unlocked: weightLost >= halfwayPoint, progress: `${weightLost.toFixed(1)}kg/${halfwayPoint.toFixed(1)}kg` },
    { name: "Transformation Complete", desc: "Reach goal weight", tokens: 10,
      unlocked: currentWeight <= goalWeight, progress: `${currentWeight}kg/${goalWeight}kg` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## 📝 TRACKING ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const totalDays = logs.length;

  // Calculate longest streak
  let longestStreak = 0;
  let currentStreak = 0;
  const sortedLogs = logs.sort(p => p.date, 'desc');
  let lastDate = null;

  for (const log of sortedLogs.array()) {
    const logDate = dv.date(log.date);
    
    if (!lastDate) {
      currentStreak = 1;
    } else {
      const diffDays = Math.floor((lastDate - logDate) / (1000 * 60 * 60 * 24));
      if (diffDays === 1) {
        currentStreak++;
      } else {
        if (currentStreak > longestStreak) {
          longestStreak = currentStreak;
        }
        currentStreak = 1;
      }
    }
    lastDate = logDate;
  }
  if (currentStreak > longestStreak) {
    longestStreak = currentStreak;
  }

  const achievements = [
    { name: "Committed Tracker", desc: "Track 3 days in a row", tokens: 1,
      unlocked: longestStreak >= 3, progress: `${longestStreak}/3 days` },
    { name: "Week Warrior", desc: "Track 7 days in a row", tokens: 2,
      unlocked: longestStreak >= 7, progress: `${longestStreak}/7 days` },
    { name: "Month Master", desc: "Track 30 days in a row", tokens: 5,
      unlocked: longestStreak >= 30, progress: `${longestStreak}/30 days` },
    { name: "Century Tracker", desc: "Track 100 days total", tokens: 5,
      unlocked: totalDays >= 100, progress: `${totalDays}/100 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## 😴 SLEEP & ROUTINE ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();
  
  const perfectMornings = logsArray.filter(p => p["morning-routine"] === true).length;
  const perfectEvenings = logsArray.filter(p => p["evening-routine"] === true).length;
  const perfectBoth = logsArray.filter(p => p["morning-routine"] === true && p["evening-routine"] === true).length;

  const achievements = [
    { name: "Morning Master", desc: "Perfect morning routine 7 days", tokens: 2,
      unlocked: perfectMornings >= 7, progress: `${perfectMornings}/7 days` },
    { name: "Early Riser Legend", desc: "Perfect mornings 30 days", tokens: 3,
      unlocked: perfectMornings >= 30, progress: `${perfectMornings}/30 days` },
    { name: "Evening Expert", desc: "Perfect evening routine 7 days", tokens: 2,
      unlocked: perfectEvenings >= 7, progress: `${perfectEvenings}/7 days` },
    { name: "Night Routine Queen", desc: "Perfect evenings 30 days", tokens: 3,
      unlocked: perfectEvenings >= 30, progress: `${perfectEvenings}/30 days` },
    { name: "Routine Royalty", desc: "Both routines perfect 7 days", tokens: 5,
      unlocked: perfectBoth >= 7, progress: `${perfectBoth}/7 days` },
    { name: "Routine Legend", desc: "Both routines perfect 30 days", tokens: 10,
      unlocked: perfectBoth >= 30, progress: `${perfectBoth}/30 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## 🎮 GAMIFICATION ACHIEVEMENTS

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();
  const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);

  // Calculate level - 10 levels with linear progression to 36,000 XP
  let level = 1;
  const levelThresholds = [0, 3600, 7200, 10800, 14400, 18000, 21600, 25200, 28800, 32400, 36000];
  for (let i = 0; i < levelThresholds.length; i++) {
    if (totalXP >= levelThresholds[i]) {
      level = i + 1;
    }
  }

  const achievements = [
    { name: "Level 3 Reached", desc: "Earn 7,200 XP", tokens: 2,
      unlocked: totalXP >= 7200, progress: `${totalXP.toLocaleString()}/7,200 XP` },
    { name: "Level 5 Reached", desc: "Earn 14,400 XP", tokens: 3,
      unlocked: totalXP >= 14400, progress: `${totalXP.toLocaleString()}/14,400 XP` },
    { name: "Level 7 Reached", desc: "Earn 21,600 XP", tokens: 5,
      unlocked: totalXP >= 21600, progress: `${totalXP.toLocaleString()}/21,600 XP` },
    { name: "Level 10 Reached", desc: "Earn 32,400 XP", tokens: 5,
      unlocked: totalXP >= 32400, progress: `${totalXP.toLocaleString()}/32,400 XP` },
    { name: "🖊️ Smart Pen Unlocked", desc: "Reach 5,000 XP milestone", tokens: 5,
      unlocked: totalXP >= 5000, progress: `${totalXP.toLocaleString()}/5,000 XP` },
    { name: "⌨️ Keyboard Unlocked", desc: "Reach 11,500 XP milestone", tokens: 5,
      unlocked: totalXP >= 11500, progress: `${totalXP.toLocaleString()}/11,500 XP` },
    { name: "📲 XIAOMI PAD UNLOCKED", desc: "Reach 36,000 XP - THE GOAL!", tokens: 10,
      unlocked: totalXP >= 36000, progress: `${totalXP.toLocaleString()}/36,000 XP` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉🎉🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

## 🌟 MORE ACHIEVEMENTS

### 🎯 Special Achievements

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array().sort((a, b) => new Date(a.date) - new Date(b.date));
  const totalDays = logsArray.length;

  // Perfect days: 200+ XP
  const perfectDays = logsArray.filter(p => p["total-xp"] >= 200);

  // Perfect Week: 7 consecutive days with 200+ XP
  let maxPerfectStreak = 0;
  let currentPerfectStreak = 0;
  let lastDate = null;

  for (const log of logsArray) {
    const xp = log["total-xp"] || 0;
    const logDate = dv.date(log.date);

    if (xp >= 200) {
      if (!lastDate) {
        currentPerfectStreak = 1;
      } else {
        const diffDays = Math.floor((logDate - lastDate) / (1000 * 60 * 60 * 24));
        if (diffDays === 1) {
          currentPerfectStreak++;
        } else {
          currentPerfectStreak = 1;
        }
      }
      if (currentPerfectStreak > maxPerfectStreak) {
        maxPerfectStreak = currentPerfectStreak;
      }
    } else {
      currentPerfectStreak = 0;
    }
    lastDate = logDate;
  }

  // Comeback Kid: detect breaks
  let maxBreakDays = 0;
  let hasComebackAfter3Days = false;
  for (let i = 1; i < logsArray.length; i++) {
    const currentDate = dv.date(logsArray[i].date);
    const prevDate = dv.date(logsArray[i-1].date);
    const breakDays = Math.floor((currentDate - prevDate) / (1000 * 60 * 60 * 24)) - 1;
    if (breakDays > maxBreakDays) maxBreakDays = breakDays;
    if (breakDays >= 3) hasComebackAfter3Days = true;
  }

  const achievements = [
    { name: "Perfect Week", desc: "Hit 200+ XP 7 days in a row", tokens: 3,
      unlocked: maxPerfectStreak >= 7, progress: `${maxPerfectStreak}/7 days` },
    { name: "Perfect Month", desc: "Hit 200+ XP 30 days in a row", tokens: 10,
      unlocked: maxPerfectStreak >= 30, progress: `${maxPerfectStreak}/30 days` },
    { name: "Comeback Kid", desc: "Bounce back after 3+ day break", tokens: 1,
      unlocked: hasComebackAfter3Days, progress: hasComebackAfter3Days ? "Unlocked!" : "Take a break first" },
    { name: "ADHD Champion", desc: "30 days consistent tracking", tokens: 3,
      unlocked: totalDays >= 30, progress: `${totalDays}/30 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

### 🧹 Cleaning Achievements

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array().sort((a, b) => new Date(a.date) - new Date(b.date));

  // Count days with at least 3 home tasks done
  const homeProperties = ["dishes_done", "kitchen_counter_wiped", "laundry", "10-min_tidy", "bathroom", "vacuuming", "dusting", "bedroom", "kitchen_cleaned"];

  // Find consecutive days with cleaning
  let maxCleaningStreak = 0;
  let currentCleaningStreak = 0;
  let lastDate = null;
  let daysAllHomeDone = 0;

  for (const log of logsArray) {
    const logDate = dv.date(log.date);
    const homeTasksDone = homeProperties.filter(prop => log[prop] === true).length;

    // All home tasks done (perfect cleaning day)
    if (homeTasksDone >= 8) daysAllHomeDone++;

    // At least 3 tasks done = daily quest
    if (homeTasksDone >= 3) {
      if (!lastDate) {
        currentCleaningStreak = 1;
      } else {
        const diffDays = Math.floor((logDate - lastDate) / (1000 * 60 * 60 * 24));
        if (diffDays === 1) {
          currentCleaningStreak++;
        } else {
          currentCleaningStreak = 1;
        }
      }
      if (currentCleaningStreak > maxCleaningStreak) {
        maxCleaningStreak = currentCleaningStreak;
      }
      lastDate = logDate;
    } else {
      currentCleaningStreak = 0;
      lastDate = null;
    }
  }

  const achievements = [
    { name: "Tidy Beginner", desc: "Daily quests 3 days in a row", tokens: 1,
      unlocked: maxCleaningStreak >= 3, progress: `${maxCleaningStreak}/3 days` },
    { name: "Cleaning Warrior", desc: "Daily quests 7 days in a row", tokens: 2,
      unlocked: maxCleaningStreak >= 7, progress: `${maxCleaningStreak}/7 days` },
    { name: "Sparkling Home", desc: "8+ home tasks in one day", tokens: 3,
      unlocked: daysAllHomeDone >= 1, progress: `${daysAllHomeDone}/1 day` },
    { name: "Home Hero", desc: "Daily quests 30 days in a row", tokens: 5,
      unlocked: maxCleaningStreak >= 30, progress: `${maxCleaningStreak}/30 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

### 🧘 Self-Care Achievements

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();

  // Self-care properties
  const selfCareProps = ["meditation", "reading_15_min", "journaling", "creative_time", "skincare", "nature_time", "hobby_time", "quality_family_time"];
  const daysWith3SelfCare = logsArray.filter(p => {
    return selfCareProps.filter(prop => p[prop] === true).length >= 3;
  }).length;

  const daysWithReading = logsArray.filter(p => p["reading_15_min"] === true).length;
  const daysWithMeditation = logsArray.filter(p => p["meditation"] === true).length;

  const achievements = [
    { name: "Self-Care Star", desc: "3+ self-care activities 7 days", tokens: 1,
      unlocked: daysWith3SelfCare >= 7, progress: `${daysWith3SelfCare}/7 days` },
    { name: "Wellness Warrior", desc: "3+ self-care activities 30 days", tokens: 3,
      unlocked: daysWith3SelfCare >= 30, progress: `${daysWith3SelfCare}/30 days` },
    { name: "Reading Champion", desc: "Read 15+ min for 7 days", tokens: 2,
      unlocked: daysWithReading >= 7, progress: `${daysWithReading}/7 days` },
    { name: "Meditation Master", desc: "Meditate 7 days", tokens: 2,
      unlocked: daysWithMeditation >= 7, progress: `${daysWithMeditation}/7 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

### 🧠 Productivity Achievements

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array().sort((a, b) => new Date(a.date) - new Date(b.date));

  // Find consecutive days with prep_tomorrow
  let maxPlanningStreak = 0;
  let currentPlanningStreak = 0;
  let lastDate = null;

  for (const log of logsArray) {
    const logDate = dv.date(log.date);
    const planned = log["prep_tomorrow"] === true;

    if (planned) {
      if (!lastDate) {
        currentPlanningStreak = 1;
      } else {
        const diffDays = Math.floor((logDate - lastDate) / (1000 * 60 * 60 * 24));
        if (diffDays === 1) {
          currentPlanningStreak++;
        } else {
          currentPlanningStreak = 1;
        }
      }
      if (currentPlanningStreak > maxPlanningStreak) {
        maxPlanningStreak = currentPlanningStreak;
      }
      lastDate = logDate;
    } else {
      currentPlanningStreak = 0;
      lastDate = null;
    }
  }

  const achievements = [
    { name: "Planner Pro", desc: "Plan tomorrow 7 days in a row", tokens: 2,
      unlocked: maxPlanningStreak >= 7, progress: `${maxPlanningStreak}/7 days` },
    { name: "Master Planner", desc: "Plan tomorrow 30 days in a row", tokens: 3,
      unlocked: maxPlanningStreak >= 30, progress: `${maxPlanningStreak}/30 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

### 📱 Digital Wellness

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();

  const daysScreenFreeMorning = logsArray.filter(p => p["screen-free_morning"] === true).length;
  const daysNoPhoneBedtime = logsArray.filter(p => p["no_phone_1h_before_bed"] === true).length;

  const achievements = [
    { name: "Screen-Free Mornings", desc: "No phone first hour for 7 days", tokens: 2,
      unlocked: daysScreenFreeMorning >= 7, progress: `${daysScreenFreeMorning}/7 days` },
    { name: "Morning Digital Master", desc: "Screen-free mornings 30 days", tokens: 5,
      unlocked: daysScreenFreeMorning >= 30, progress: `${daysScreenFreeMorning}/30 days` },
    { name: "Bedtime Digital Detox", desc: "No phone 1h before bed for 7 days", tokens: 2,
      unlocked: daysNoPhoneBedtime >= 7, progress: `${daysNoPhoneBedtime}/7 days` },
    { name: "Evening Digital Master", desc: "Bedtime detox 30 days", tokens: 5,
      unlocked: daysNoPhoneBedtime >= 30, progress: `${daysNoPhoneBedtime}/30 days` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

### 🌟 Legendary

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date);

if (logs.length === 0) {
  dv.paragraph("**Start tracking to see achievements!**");
} else {
  const logsArray = logs.array();
  const goalWeight = 65;

  // Check if at goal weight for 30 consecutive days
  let daysAtGoal = 0;
  let maxConsecutiveDaysAtGoal = 0;
  let currentConsecutiveAtGoal = 0;
  let lastDate = null;

  for (const log of logsArray) {
    const logDate = dv.date(log.date);
    const weight = log.weight || 999;

    if (weight <= goalWeight) {
      daysAtGoal++;
      if (!lastDate) {
        currentConsecutiveAtGoal = 1;
      } else {
        const diffDays = Math.floor((logDate - lastDate) / (1000 * 60 * 60 * 24));
        if (diffDays === 1) {
          currentConsecutiveAtGoal++;
        } else {
          currentConsecutiveAtGoal = 1;
        }
      }
      if (currentConsecutiveAtGoal > maxConsecutiveDaysAtGoal) {
        maxConsecutiveDaysAtGoal = currentConsecutiveAtGoal;
      }
      lastDate = logDate;
    } else {
      currentConsecutiveAtGoal = 0;
      lastDate = null;
    }
  }

  // Count total achievements unlocked (estimate)
  const allLogs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
  const totalXP = allLogs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);

  // Rough achievement count (this is simplified - in reality you'd count all achievements)
  let achievementCount = 0;
  if (allLogs.length >= 3) achievementCount++;
  if (allLogs.length >= 7) achievementCount++;
  if (allLogs.length >= 30) achievementCount++;
  if (allLogs.length >= 100) achievementCount++;
  if (totalXP >= 7200) achievementCount++;
  if (totalXP >= 14400) achievementCount++;
  if (totalXP >= 21600) achievementCount++;
  if (totalXP >= 5000) achievementCount++;
  if (totalXP >= 11500) achievementCount++;
  // Add more based on actual unlocked achievements...
  // This is a simplified version - you could make this more accurate

  const achievements = [
    { name: "Transformation Legend", desc: "Reach + maintain goal weight 30 days", tokens: 15,
      unlocked: maxConsecutiveDaysAtGoal >= 30, progress: `${maxConsecutiveDaysAtGoal}/30 days at goal` },
    { name: "Fitness Quest Champion", desc: "Unlock 70+ achievements", tokens: 20,
      unlocked: achievementCount >= 70, progress: `~${achievementCount}/70 achievements` },
  ];

  for (const ach of achievements) {
    const status = ach.unlocked ? "✅" : "🔒";
    const emoji = ach.unlocked ? "🎉🎉🎉" : "";
    dv.paragraph(`${status} **${ach.name}** - ${ach.desc} (${ach.tokens} token${ach.tokens > 1 ? 's' : ''}) ${emoji}`);
    if (!ach.unlocked) {
      dv.paragraph(`   Progress: ${ach.progress}`);
    }
  }
}
```

---

**[[Dashboard|← Back to Dashboard]]**

---

_All main achievements auto-track! Keep logging daily to watch them unlock! 🎉_
