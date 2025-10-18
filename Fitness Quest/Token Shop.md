---
type: fitness-token-shop
tags:
  - fitness
  - gamification
  - rewards
updated: 2025-10-16
---

# 🏪 TOKEN SHOP

> Spend your hard-earned tokens on rewards!

**[[Dashboard|← Back to Dashboard]]**

---

## 💰 YOUR TOKEN BALANCE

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

  dv.header(2, `💰 ${totalTokens} Tokens Available 🎫`);
  dv.paragraph(`**Achievements Unlocked:** ${achievementsUnlocked}/80`);
  dv.paragraph("");

  // Check XP milestones
  dv.header(3, "🎯 XP Milestones Status");
  if (totalXP >= 36000) {
    dv.paragraph("✅ **36,000 XP Milestone:** TABLET UNLOCKED! 🎉");
  } else if (totalXP >= 11500) {
    dv.paragraph("✅ **11,500 XP Milestone:** Keyboard Budget unlocked");
    dv.paragraph(`🔒 **36,000 XP Milestone:** ${totalXP}/36,000 XP (${Math.floor((totalXP/36000)*100)}%)`);
  } else if (totalXP >= 5000) {
    dv.paragraph("✅ **5,000 XP Milestone:** Smart Pen unlocked");
    dv.paragraph(`🔒 **11,500 XP Milestone:** ${totalXP}/11,500 XP (${Math.floor((totalXP/11500)*100)}%)`);
  } else {
    dv.paragraph(`🔒 **5,000 XP Milestone:** ${totalXP}/5,000 XP (${Math.floor((totalXP/5000)*100)}%)`);
  }

  dv.paragraph("");
  dv.paragraph("**[[Achievements|→ Unlock More Achievements to Earn Tokens]]**");
}
```

---

## 🎁 HOW THE SYSTEM WORKS

### Dual Currency System

1. **XP (Experience Points)** → Unlocks PERMISSION to buy rewards
   - Earned daily through habits, fitness, and nutrition
   - 5,000 XP = Can buy Smart Pen (~1 month)
   - 11,500 XP = Can buy Keyboard (~2 months)
   - 36,000 XP = Can buy XIAOMI PAD 7 PRO (~6 months)

2. **Tokens 🎫** → PROGRESS CHECKPOINTS (NOT consumed!)
   - Earned by unlocking achievements
   - Each achievement = 1-10 tokens
   - Prove you're achieving variety, not just grinding one thing
   - Tokens stay with you - use them for treats anytime!

**Example:** To get the Smart Pen:
- ✅ Reach 5,000 XP (unlocks permission)
- ✅ Have 15+ tokens (proves achievement variety)
- ✅ Go buy it! (tokens NOT consumed)

---

## 📱 MEGA REWARDS: TABLET SETUP (~645€)

### 🖊️ Xiaomi Smart Pen (~97€)
**Requirements:**
- ✅ 5,000 XP milestone reached (~1 month of tracking)
- 🎫 15 tokens earned (proves achievement variety)

**Status:**
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const totalXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

if (totalXP >= 5000) {
  dv.paragraph("✅ **UNLOCKED!** You can buy this now!");
} else {
  const remaining = 5000 - totalXP;
  const percent = Math.floor((totalXP / 5000) * 100);
  const daysLeft = Math.ceil(remaining / 200);
  dv.paragraph(`🔒 Locked - Need ${remaining} more XP (${percent}% complete)`);
  dv.paragraph(`📅 Estimated: ~${daysLeft} days at 200 XP/day`);
}
```

---

### ⌨️ Keyboard Budget (120€)
**Requirements:**
- ✅ 11,500 XP milestone reached (~2 months total)
- 🎫 30 tokens earned (proves solid progress)

**Choose your keyboard:**
- **Pro Keyboard Cover:** ~119€ (full budget)
- **Normal Keyboard Cover:** ~72€ + 48€ for accessories

**Status:**
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const totalXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

if (totalXP >= 11500) {
  dv.paragraph("✅ **UNLOCKED!** Choose your keyboard option!");
} else {
  const remaining = 11500 - totalXP;
  const percent = Math.floor((totalXP / 11500) * 100);
  const daysLeft = Math.ceil(remaining / 200);
  dv.paragraph(`🔒 Locked - Need ${remaining} more XP (${percent}% complete)`);
  dv.paragraph(`📅 Estimated: ~${daysLeft} days at 200 XP/day`);
}
```

---

### 📲 XIAOMI PAD 7 PRO (~429€)
**Requirements:**
- ✅ 36,000 XP milestone reached (~6 months total)
- 🎫 70 tokens earned (proves mastery of achievements)

**THE BIG PRIZE!** 🎉

**Status:**
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"').where(p => p.type === "daily-habits");
const totalXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

if (totalXP >= 36000) {
  dv.paragraph("✅ **UNLOCKED!** GO BUY IT NOW! 🎉🎉🎉");
  dv.paragraph("**YOU DID IT! 6 months of dedication paid off!**");
} else {
  const remaining = 36000 - totalXP;
  const percent = Math.floor((totalXP / 36000) * 100);
  const daysLeft = Math.ceil(remaining / 200);
  const weeksLeft = Math.ceil(daysLeft / 7);
  dv.paragraph(`🔒 Locked - Need ${remaining} more XP (${percent}% complete)`);
  dv.paragraph(`📅 Estimated: ~${daysLeft} days (~${weeksLeft} weeks) at 200 XP/day`);
}
```

---

## 🎁 TREAT YOURSELF REWARDS

**Use your tokens anytime!** These treats cost tokens, but unlike big rewards, you can claim them whenever you want!

### Small Treats (2-3 tokens each)
- ☕ **Café Visit** - 2 tokens - Favorite coffee + pastry
- 🍿 **Movie Night** - 2 tokens - Cinema or streaming with snacks
- 📚 **Book Purchase** - 3 tokens - Any book you want
- 🎮 **Game/DLC** - 3 tokens - New game or downloadable content
- 🧖 **Sauna Session** - 3 tokens - Relaxation time

### Medium Treats (5-10 tokens each)
- 💅 **Mani/Pedi** - 5 tokens - Nail care session
- 🎨 **Art Supplies** - 5 tokens - Creative materials
- 🍽️ **Restaurant Visit** - 8 tokens - Nice dinner out
- 🛍️ **Shopping Budget (50€)** - 10 tokens - Personal shopping
- 🎵 **Concert/Event Ticket** - 10 tokens - Live entertainment

### Luxury Treats (15-20 tokens each)
- 💆 **Full Massage** - 15 tokens - Professional massage session
- 🌟 **Spa Day** - 15 tokens - Full spa experience
- 🛍️ **Shopping Spree (100€)** - 20 tokens - Bigger budget
- 🎪 **Special Experience** - 20 tokens - Adventure/activity

**Remember:** Tokens are NOT consumed by treats - mark them off yourself when you actually claim them!

---

## 🎁 WEEKLY XP BONUS REWARDS

These rewards are available based on weekly XP totals!

### 🥉 Bronze Tier (250+ XP/week)
**Rewards:**
- ☕ Café visit with favorite drink
- 🧖 Sauna session
- 🎮 New game or DLC
- 📚 New book
- 🍿 Movie night with snacks

**Status:**
```dataviewjs
const today = dv.date('today');
const weekStart = today.minus({ days: today.weekday });
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= weekStart);
const weeklyXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

if (weeklyXP >= 250) {
  dv.paragraph("✅ **UNLOCKED THIS WEEK!** Treat yourself!");
} else {
  dv.paragraph(`🔒 ${weeklyXP}/250 XP this week (${Math.floor((weeklyXP/250)*100)}%)`);
}
```

---

### 🥈 Silver Tier (350+ XP/week)
**Rewards:**
- 🍽️ Nice restaurant visit
- 🛍️ Shopping 50€ budget
- 💅 Mani/pedi
- 🎨 Art supplies
- 🎵 Concert/event ticket

**Status:**
```dataviewjs
const today = dv.date('today');
const weekStart = today.minus({ days: today.weekday });
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= weekStart);
const weeklyXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

if (weeklyXP >= 350) {
  dv.paragraph("✅ **UNLOCKED THIS WEEK!** Well earned!");
} else {
  dv.paragraph(`🔒 ${weeklyXP}/350 XP this week (${Math.floor((weeklyXP/350)*100)}%)`);
}
```

---

### 🥇 Gold Tier (450+ XP/week)
**Rewards:**
- 💆 Full massage session
- 🛍️ Shopping 100€ budget
- 🎪 Special experience/adventure
- 🌟 Spa day
- 🎁 Premium self-care item

**Status:**
```dataviewjs
const today = dv.date('today');
const weekStart = today.minus({ days: today.weekday });
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.date >= weekStart);
const weeklyXP = logs.length > 0 ? logs.array().map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0) : 0;

if (weeklyXP >= 450) {
  dv.paragraph("✅ **LEGENDARY WEEK!** You earned this! 🌟");
} else {
  dv.paragraph(`🔒 ${weeklyXP}/450 XP this week (${Math.floor((weeklyXP/450)*100)}%)`);
}
```

---

## 💡 EARNING STRATEGIES

### Fast Token Gain
1. **Consistency is key** → Tracking achievements (easy tokens)
2. **Hit protein goals** → Multiple protein achievements available
3. **Walk daily** → Steps achievements stack up
4. **Train regularly** → Workout achievements
5. **Master routines** → Morning/evening perfection = tokens

### Fast XP Gain
1. **Hit protein goal daily** (60 XP potential)
2. **Get 12k+ steps** (50 XP)
3. **Train 2x/week** (100 XP/week)
4. **Maintain streaks** (bonus XP)
5. **Complete all daily habits** (max XP)

### Pro Tips
- **Don't skip tracking** → Lost XP + lost achievement progress
- **Focus on consistency** → Streaks = big achievements
- **Stack your wins** → Multiple achievements at once
- **Use period bonus** → Auto +20 XP daily during period

---

## 📊 REWARD TRACKING (Manual)

### Claimed Rewards Log

Track what you've actually bought/claimed:

| Date | Reward | XP Milestone | Tokens Used | Notes |
|------|--------|--------------|-------------|-------|
| - | - | - | - | - |

---

**[[Dashboard|← Back to Dashboard]]** | **[[Achievements|View Achievements]]** | **[[Progress Tracker|Track Progress]]**

---

_Remember: The system is to make fitness FUN! The real reward is your health and transformation! 💪✨_
