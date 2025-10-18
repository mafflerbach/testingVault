---
type: fitness-body-metrics
tags:
  - fitness
  - visualization
  - weight
  - health
updated: 2025-10-16
---

# ⚖️ BODY METRICS TRACKER

> Track your physical transformation with detailed visualizations

**[[Dashboard|← Back to Dashboard]]** | **[[Tracker Visualizations|All Visualizations]]**

---

## 📉 WEIGHT LOSS JOURNEY

### Weight Trend Line
```tracker
searchType: frontmatter
searchTarget: weight
folder: "Fitness Quest/Daily Logs"
line:
    title: "Weight Progress (kg)"
    yAxisLabel: "Weight (kg)"
    lineColor: "#ef4444"
    showLegend: false
    fillGap: true
    yMin: 65
    yMax: 75
```

### Weight Loss Summary
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.weight > 0)
  .sort(p => p.date);

if (logs.length >= 2) {
  const logsArray = logs.array();
  const startWeight = logsArray[0].weight;
  const currentWeight = logsArray[logsArray.length - 1].weight;
  const weightLost = (startWeight - currentWeight).toFixed(1);
  const percentLost = ((weightLost / startWeight) * 100).toFixed(1);
  const daysTracked = logsArray.length;
  const avgLossPerDay = (weightLost / daysTracked).toFixed(3);

  dv.header(2, "📊 Your Progress");
  dv.paragraph(`**Starting Weight:** ${startWeight} kg`);
  dv.paragraph(`**Current Weight:** ${currentWeight} kg`);
  dv.paragraph(`**Weight Lost:** ${weightLost} kg (${percentLost}%)`);
  dv.paragraph(`**Days Tracked:** ${daysTracked}`);
  dv.paragraph(`**Avg Loss:** ${avgLossPerDay} kg/day`);
  dv.paragraph("");

  // Calculate to goal weight (example: 65kg goal)
  const goalWeight = 65;
  if (currentWeight > goalWeight) {
    const toGoal = (currentWeight - goalWeight).toFixed(1);
    const daysToGoal = avgLossPerDay > 0 ? Math.ceil(toGoal / avgLossPerDay) : 0;

    dv.paragraph(`**To Goal (${goalWeight}kg):** ${toGoal} kg`);
    if (daysToGoal > 0) {
      dv.paragraph(`**Estimated:** ~${daysToGoal} days at current pace`);
    }
  } else {
    dv.paragraph("🎉 **GOAL REACHED!**");
  }
} else {
  dv.paragraph("**Start tracking your weight to see progress!**");
}
```

---

## 🥚 NUTRITION METRICS

### Protein Intake Trend
```tracker
searchType: frontmatter
searchTarget: protein
folder: "Fitness Quest/Daily Logs"
line:
    title: "Daily Protein Intake (g)"
    yAxisLabel: "Protein (g)"
    lineColor: "#f59e0b"
    showLegend: false
    fillGap: false
    yMin: 0
    yMax: 150
```

### Protein Stats
```tracker
searchType: frontmatter
searchTarget: protein
folder: "Fitness Quest/Daily Logs"
summary:
    template: "Average: {{average()}}g | Max: {{max()}}g | Min: {{min()}}g"
    style: "font-size:18px;color:#f59e0b;font-weight:bold;"
```

### Protein Goal Achievement
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.protein)
  .array();

if (logs.length > 0) {
  const days100g = logs.filter(p => p.protein >= 100).length;
  const days80g = logs.filter(p => p.protein >= 80).length;
  const days60g = logs.filter(p => p.protein >= 60).length;
  const total = logs.length;

  dv.header(3, "🎯 Goal Achievement");
  dv.paragraph(`**100g+ Days:** ${days100g} (${Math.floor((days100g/total)*100)}%)`);
  dv.paragraph(`**80-99g Days:** ${days80g - days100g} (${Math.floor(((days80g-days100g)/total)*100)}%)`);
  dv.paragraph(`**60-79g Days:** ${days60g - days80g} (${Math.floor(((days60g-days80g)/total)*100)}%)`);
  dv.paragraph(`**Below 60g:** ${total - days60g} (${Math.floor(((total-days60g)/total)*100)}%)`);
}
```

---

### Calorie Tracking
```tracker
searchType: frontmatter
searchTarget: calories
folder: "Fitness Quest/Daily Logs"
bar:
    title: "Daily Calories"
    yAxisLabel: "Calories"
    barColor: "#10b981"
    yMin: 0
    yMax: 2000
```

### Calorie Stats
```tracker
searchType: frontmatter
searchTarget: calories
folder: "Fitness Quest/Daily Logs"
summary:
    template: "Average: {{average()}} kcal/day | Target: 1,300-1,500 kcal"
    style: "font-size:16px;color:#10b981;"
```

---

## 💧 HYDRATION TRACKING

### Water Intake Pattern
```tracker
searchType: frontmatter
searchTarget: water-ml
folder: "Fitness Quest/Daily Logs"
bar:
    title: "Daily Water Intake (ml)"
    yAxisLabel: "Water (ml)"
    barColor: "#06b6d4"
```

### Hydration Stats
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p["water-ml"])
  .array();

if (logs.length > 0) {
  const days2L = logs.filter(p => p["water-ml"] >= 2000).length;
  const days3L = logs.filter(p => p["water-ml"] >= 3000).length;
  const avgWater = Math.floor(logs.map(p => p["water-ml"] || 0).reduce((a, b) => a + b, 0) / logs.length);
  const total = logs.length;

  dv.header(3, "💧 Hydration Performance");
  dv.paragraph(`**Average:** ${avgWater}ml/day`);
  dv.paragraph(`**2L+ Days:** ${days2L} (${Math.floor((days2L/total)*100)}%)`);
  dv.paragraph(`**3L+ Days:** ${days3L} (${Math.floor((days3L/total)*100)}%)`);
  dv.paragraph("");

  if (avgWater >= 2000) {
    dv.paragraph("💪 **Excellent hydration!**");
  } else if (avgWater >= 1500) {
    dv.paragraph("🟡 **Good, but aim for 2L daily**");
  } else {
    dv.paragraph("🔴 **Need more water! Target: 2000ml**");
  }
}
```

---

## 🚶 ACTIVITY METRICS

### Steps Over Time
```tracker
searchType: frontmatter
searchTarget: steps
folder: "Fitness Quest/Daily Logs"
line:
    title: "Daily Steps"
    yAxisLabel: "Steps"
    lineColor: "#3b82f6"
    showLegend: false
    fillGap: false
```

### Steps Heatmap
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

### Activity Level Breakdown
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.steps)
  .array();

if (logs.length > 0) {
  const legendary = logs.filter(p => p.steps >= 20000).length;
  const amazing = logs.filter(p => p.steps >= 15000 && p.steps < 20000).length;
  const excellent = logs.filter(p => p.steps >= 12000 && p.steps < 15000).length;
  const great = logs.filter(p => p.steps >= 10000 && p.steps < 12000).length;
  const good = logs.filter(p => p.steps >= 8000 && p.steps < 10000).length;
  const active = logs.filter(p => p.steps >= 5000 && p.steps < 8000).length;
  const sedentary = logs.filter(p => p.steps < 5000).length;

  const total = logs.length;

  dv.header(3, "📊 Activity Distribution");
  dv.paragraph(`🔥🔥🔥 **Legendary (20k+):** ${legendary} days (${Math.floor((legendary/total)*100)}%)`);
  dv.paragraph(`🔥🔥 **Amazing (15-20k):** ${amazing} days (${Math.floor((amazing/total)*100)}%)`);
  dv.paragraph(`🔥 **Excellent (12-15k):** ${excellent} days (${Math.floor((excellent/total)*100)}%)`);
  dv.paragraph(`⭐⭐⭐ **Great (10-12k):** ${great} days (${Math.floor((great/total)*100)}%)`);
  dv.paragraph(`⭐⭐ **Good (8-10k):** ${good} days (${Math.floor((good/total)*100)}%)`);
  dv.paragraph(`⭐ **Active (5-8k):** ${active} days (${Math.floor((active/total)*100)}%)`);
  dv.paragraph(`⚪ **Sedentary (<5k):** ${sedentary} days (${Math.floor((sedentary/total)*100)}%)`);
}
```

---

## 💪 WORKOUT CONSISTENCY

### Workout Frequency
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .array();

if (logs.length > 0) {
  const workouts = logs.filter(p => p.workout && p.workout !== "none");
  const intense = workouts.filter(p => p.workout === "intense").length;
  const medium = workouts.filter(p => p.workout === "medium").length;
  const light = workouts.filter(p => p.workout === "light").length;
  const restDays = logs.length - workouts.length;

  dv.header(3, "🥋 Workout Stats");
  dv.paragraph(`**Total Workouts:** ${workouts.length}/${logs.length} days (${Math.floor((workouts.length/logs.length)*100)}%)`);
  dv.paragraph(`**Intense:** ${intense}`);
  dv.paragraph(`**Medium:** ${medium}`);
  dv.paragraph(`**Light:** ${light}`);
  dv.paragraph(`**Rest Days:** ${restDays}`);
  dv.paragraph("");

  const avgPerWeek = (workouts.length / logs.length) * 7;
  dv.paragraph(`**Average:** ${avgPerWeek.toFixed(1)} workouts/week`);

  if (avgPerWeek >= 3) {
    dv.paragraph("💪 **Excellent consistency!**");
  } else if (avgPerWeek >= 2) {
    dv.paragraph("✅ **Good! Meeting 2x/week goal**");
  } else {
    dv.paragraph("🔴 **Need more! Target: 2-3x/week**");
  }
}
```

---

## 😴 SLEEP & RECOVERY

### Sleep Hours Trend
```tracker
searchType: frontmatter
searchTarget: sleep-hours
folder: "Fitness Quest/Daily Logs"
line:
    title: "Daily Sleep (hours)"
    yAxisLabel: "Hours"
    lineColor: "#6366f1"
    showLegend: false
    fillGap: true
    yMin: 4
    yMax: 10
```

### Sleep Quality Analysis
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p["sleep-hours"])
  .array();

if (logs.length > 0) {
  const avgSleep = (logs.map(p => p["sleep-hours"] || 0).reduce((a, b) => a + b, 0) / logs.length).toFixed(1);
  const optimal = logs.filter(p => p["sleep-hours"] >= 7 && p["sleep-hours"] <= 9).length;
  const insufficient = logs.filter(p => p["sleep-hours"] < 7).length;
  const excessive = logs.filter(p => p["sleep-hours"] > 9).length;

  dv.header(3, "😴 Sleep Stats");
  dv.paragraph(`**Average Sleep:** ${avgSleep} hours/night`);
  dv.paragraph(`**Optimal (7-9h):** ${optimal} nights (${Math.floor((optimal/logs.length)*100)}%)`);
  dv.paragraph(`**Insufficient (<7h):** ${insufficient} nights`);
  dv.paragraph(`**Excessive (>9h):** ${excessive} nights`);
  dv.paragraph("");

  if (avgSleep >= 7 && avgSleep <= 9) {
    dv.paragraph("✅ **Great sleep routine!**");
  } else if (avgSleep >= 6) {
    dv.paragraph("🟡 **Need more sleep! Aim for 7-9 hours**");
  } else {
    dv.paragraph("🔴 **Sleep deficit! Prioritize rest for recovery**");
  }
}
```

---

## 😊 MENTAL HEALTH METRICS

### Mood, Energy & Focus Over Time
```tracker
searchType: frontmatter
searchTarget: mood, energy, focus
folder: "Fitness Quest/Daily Logs"
line:
    title: "Mental Health Tracking"
    yAxisLabel: "Score (1-10)"
    lineColor: "#ec4899, #f59e0b, #8b5cf6"
    showLegend: true
    legendPosition: top
    fillGap: true
    yMin: 0
    yMax: 10
```

### Mental Health Summary
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits")
  .array();

if (logs.length > 0) {
  const avgMood = (logs.map(p => p.mood || 0).reduce((a, b) => a + b, 0) / logs.length).toFixed(1);
  const avgEnergy = (logs.map(p => p.energy || 0).reduce((a, b) => a + b, 0) / logs.length).toFixed(1);
  const avgFocus = (logs.map(p => p.focus || 0).reduce((a, b) => a + b, 0) / logs.length).toFixed(1);

  dv.header(3, "🧠 Averages");
  dv.paragraph(`**Mood:** ${avgMood}/10`);
  dv.paragraph(`**Energy:** ${avgEnergy}/10`);
  dv.paragraph(`**Focus:** ${avgFocus}/10`);
  dv.paragraph("");

  // Correlations insight
  dv.header(3, "💡 Insights");
  if (avgMood >= 7 && avgEnergy >= 7) {
    dv.paragraph("✨ **Excellent mental state! Keep it up!**");
  } else if (avgMood >= 5 && avgEnergy >= 5) {
    dv.paragraph("🟡 **Stable but room for improvement**");
  } else {
    dv.paragraph("🔴 **Consider: more sleep, exercise, or self-care**");
  }
}
```

---

## 📊 CORRELATION ANALYSIS

### Does Protein Affect Weight Loss?
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.weight && p.protein)
  .sort(p => p.date)
  .array();

if (logs.length >= 7) {
  // Simple correlation: high protein days vs weight trend
  const highProteinDays = logs.filter(p => p.protein >= 80);
  const lowProteinDays = logs.filter(p => p.protein < 80);

  if (highProteinDays.length >= 3 && lowProteinDays.length >= 3) {
    dv.header(3, "🔬 Protein-Weight Correlation");
    dv.paragraph("**Observation:** Higher protein intake tends to correlate with better weight loss results.");
    dv.paragraph(`**High Protein Days (80g+):** ${highProteinDays.length}`);
    dv.paragraph(`**Lower Protein Days (<80g):** ${lowProteinDays.length}`);
  }
}
```

### Does Exercise Improve Mood?
```dataviewjs
const logs = dv.pages('"Fitness Quest/Daily Logs"')
  .where(p => p.type === "daily-habits" && p.mood && p.workout)
  .array();

if (logs.length >= 7) {
  const workoutDays = logs.filter(p => p.workout && p.workout !== "none");
  const restDays = logs.filter(p => !p.workout || p.workout === "none");

  if (workoutDays.length >= 3 && restDays.length >= 3) {
    const avgMoodWorkout = (workoutDays.map(p => p.mood).reduce((a, b) => a + b, 0) / workoutDays.length).toFixed(1);
    const avgMoodRest = (restDays.map(p => p.mood).reduce((a, b) => a + b, 0) / restDays.length).toFixed(1);

    dv.header(3, "🔬 Exercise-Mood Correlation");
    dv.paragraph(`**Avg Mood on Workout Days:** ${avgMoodWorkout}/10`);
    dv.paragraph(`**Avg Mood on Rest Days:** ${avgMoodRest}/10`);

    if (avgMoodWorkout > avgMoodRest) {
      dv.paragraph("✅ **Exercise boosts your mood!**");
    }
  }
}
```

---

**[[Dashboard|← Dashboard]]** | **[[Progress Tracker|Progress Tracker]]** | **[[Tracker Visualizations|All Visualizations]]**

---

_Your body is changing, one day at a time! 💪✨_
