---
type: fitness-tracker-viz
tags:
  - fitness
  - visualization
  - tracker
updated: 2025-10-16
---

# 📊 TRACKER VISUALIZATIONS

> Visual progress tracking powered by Obsidian Tracker plugin

**[[Dashboard|← Back to Dashboard]]**

---

## 🎮 XP & LEVELING

### Daily XP Earned
```tracker
searchType: frontmatter
searchTarget: total-xp
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Daily XP Progress"
    yAxisLabel: "XP"
    lineColor: "#8b5cf6"
    showLegend: false
    fillGap: true
```

### Cumulative XP (Progress to Tablet)

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .sort(p => p.date);

if (logs.length > 0) {
  const logsArray = logs.array();
  const totalXP = logsArray.map(p => p["total-xp"] || 0).reduce((a, b) => a + b, 0);

  // Calculate progress to each milestone
  const milestones = [
    { name: "Smart Pen", xp: 5000, emoji: "🖊️" },
    { name: "Keyboard", xp: 11500, emoji: "⌨️" },
    { name: "Tablet", xp: 36000, emoji: "📲" }
  ];

  dv.header(3, `🎮 Total XP: ${totalXP.toLocaleString()}`);
  dv.paragraph("");

  for (const milestone of milestones) {
    const progress = Math.min(100, Math.floor((totalXP / milestone.xp) * 100));
    const bar = "█".repeat(Math.floor(progress / 5)) + "░".repeat(20 - Math.floor(progress / 5));
    const status = totalXP >= milestone.xp ? `✅ UNLOCKED!` : `${progress}%`;

    dv.paragraph(`**${milestone.emoji} ${milestone.name} (${milestone.xp.toLocaleString()} XP):** ${status}`);
    dv.paragraph("```");
    dv.paragraph(bar);
    dv.paragraph("```");
  }
} else {
  dv.paragraph("**Start tracking to see progress!**");
}
```

**Milestones:**
- 🖊️ Smart Pen: 5,000 XP
- ⌨️ Keyboard: 11,500 XP
- 📲 Tablet: 36,000 XP

---

## 🚶 STEPS TRACKING

### Daily Steps
```tracker
searchType: frontmatter
searchTarget: steps
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Daily Steps"
    yAxisLabel: "Steps"
    lineColor: "#3b82f6"
    showLegend: false
    fillGap: false
```

### Steps Heatmap (Monthly View)
```tracker
searchType: frontmatter
searchTarget: steps
folder: "Fitness Quest/Daily Logs"
month:
    mode: circle
    color: steelblue
    threshold: 5000, 10000, 15000
    dataset: 0, 0, 0
```

### Average Steps This Month
```tracker
searchType: frontmatter
searchTarget: steps
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
summary:
    template: "Average: {{average()}} steps/day"
    style: "font-size:20px;color:#3b82f6;font-weight:bold;"
```

---

## 🥚 PROTEIN TRACKING

### Daily Protein Intake
```tracker
searchType: frontmatter
searchTarget: protein
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Daily Protein (g)"
    yAxisLabel: "Protein (g)"
    lineColor: "#f59e0b"
    showLegend: false
    fillGap: false
    yMin: 0
    yMax: 150
```

### Protein Goal Achievement
```tracker
searchType: frontmatter
searchTarget: protein
folder: "Fitness Quest/Daily Logs"
month:
    mode: circle
    color: orange
    threshold: 60, 80, 100
    dataset: 0, 0, 0
```

---

## ⚖️ WEIGHT PROGRESS

### Weight Loss Trend
```tracker
searchType: frontmatter
searchTarget: weight
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Weight Trend (kg)"
    yAxisLabel: "Weight (kg)"
    lineColor: "#ef4444"
    showLegend: false
    fillGap: true
    yMin: 65
    yMax: 75
```

### Weight Change Summary
```tracker
searchType: frontmatter
searchTarget: weight
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
summary:
    template: "Average: {{average()}}kg | Highest: {{max()}}kg | Lowest: {{min()}}kg"
    style: "font-size:18px;color:#ef4444;"
```

---

## 💧 HYDRATION TRACKING

### Daily Water Intake
```tracker
searchType: frontmatter
searchTarget: water-ml
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
bar:
    title: "Daily Water Intake (ml)"
    yAxisLabel: "Water (ml)"
    barColor: "#06b6d4"
```

### Water Goal Heatmap
```tracker
searchType: frontmatter
searchTarget: water-ml
folder: "Fitness Quest/Daily Logs"
month:
    mode: circle
    color: cyan
    threshold: 1500, 2000, 3000
    dataset: 0, 0, 0
```

---

## 🔥 WORKOUT CONSISTENCY

### Workout Frequency

```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits");

if (logs.length > 0) {
  const logsArray = logs.array();
  const workouts = logsArray.filter(p => p.workout && p.workout !== "none");
  const total = logsArray.length;

  dv.paragraph(`**Total Workouts:** ${workouts.length}/${total} days (${Math.floor((workouts.length/total)*100)}%)`);
  dv.paragraph(`**Light:** ${logsArray.filter(p => p.workout === "light").length}`);
  dv.paragraph(`**Medium:** ${logsArray.filter(p => p.workout === "medium").length}`);
  dv.paragraph(`**Intense:** ${logsArray.filter(p => p.workout === "intense").length}`);
} else {
  dv.paragraph("**No workout data yet!**");
}
```

---

## 📈 MOOD & ENERGY

### Daily Mood Tracking
```tracker
searchType: frontmatter
searchTarget: mood
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Daily Mood (1-10)"
    yAxisLabel: "Mood"
    lineColor: "#ec4899"
    showLegend: false
    fillGap: true
    yMin: 0
    yMax: 10
```

### Daily Energy Tracking
```tracker
searchType: frontmatter
searchTarget: energy
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Daily Energy (1-10)"
    yAxisLabel: "Energy"
    lineColor: "#f59e0b"
    showLegend: false
    fillGap: true
    yMin: 0
    yMax: 10
```

### Daily Focus Tracking
```tracker
searchType: frontmatter
searchTarget: focus
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
line:
    title: "Daily Focus (1-10)"
    yAxisLabel: "Focus"
    lineColor: "#8b5cf6"
    showLegend: false
    fillGap: true
    yMin: 0
    yMax: 10
```

---

## 🎯 QUICK STATS

### This Month Summary
```tracker
searchType: frontmatter
searchTarget: total-xp
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
summary:
    template: "Total XP This Month: {{sum()}}"
    style: "font-size:20px;color:#8b5cf6;font-weight:bold;margin-bottom:10px;"
```

```tracker
searchType: frontmatter
searchTarget: steps
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
summary:
    template: "Average Steps: {{average()}} per day"
    style: "font-size:18px;color:#3b82f6;margin-bottom:10px;"
```

```tracker
searchType: frontmatter
searchTarget: protein
folder: "Fitness Quest/Daily Logs"
startDate: 2025-10-01
summary:
    template: "Average Protein: {{average()}}g per day"
    style: "font-size:18px;color:#f59e0b;margin-bottom:10px;"
```

---

## 💡 TIPS FOR USING THESE VISUALIZATIONS

1. **Daily Check-in**: Look at your XP and steps trends
2. **Weekly Review**: Check the heatmaps to see consistency patterns
3. **Monthly Analysis**: Use cumulative XP to predict milestone dates
4. **Motivation**: Weight trend line shows your progress over time
5. **Adjust Goals**: If protein/water averages are low, focus there

**Note:** All charts update automatically as you log your daily habits!

---

**[[Dashboard|← Back to Dashboard]]** | **[[Progress Tracker|Progress Tracker]]** | **[[Token Shop|Token Shop]]**

---

_Visual progress makes motivation easier! 📊✨_
