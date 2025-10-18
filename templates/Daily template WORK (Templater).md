---
date: <% tp.file.title %>
type: daily-work
habits-page: "[[Fitness Quest/Daily Logs/<% tp.file.title %>]]"
weight:
steps:
total-xp: 0
title: <% tp.file.title %>
journal: journal
---

<%*
// Auto-create habits page with template!
const date = tp.file.title;
const habitsFolder = "Fitness Quest/Daily Logs";
const habitsPath = `${habitsFolder}/${date}.md`;

// Check if habits page exists
const habitsExists = await tp.file.exists(habitsPath);

if (!habitsExists) {
    // Create habits page from template
    const habitsTemplate = tp.file.find_tfile("Daily template HABITS (Templater)");
    
    if (habitsTemplate) {
        await tp.file.create_new(
            habitsTemplate,
            date,
            false,
            habitsFolder
        );
    }
} else {
console.log(habitsPath);

}
%>

<% await tp.file.rename(tp.file.title)%>
<% await tp.file.move("Calendar/Dailies/"+tp.file.title) %>

#### Journal
```calendar-nav
```

> [!tip] 🌟 Track Today's Habits & Fitness
> **Go to:** [[Fitness Quest/Daily Logs/<% tp.file.title %>]]
> Track your steps, meals, habits and earn XP!
> 
> ✨ _Habits page auto-created with template!_

---

## My Tickets
 ```jira-search
xxxxxxx
 ```

---

## Todos

---

## Timeblocks

| Time | Title | Links | tags |
| ---- | ----- | ----- | ---- |
|      |       |       |      |

---

## Active Projects Status
```tasks
not done
path includes Tickets
group by filename
```

---

## My Daily Output

---

## Current Sprint
> [!info]- Current Sprint
> ```jira-search
xxxxxxx
> ```

---

## Tickets to check
```dataview 
TASK
Where  contains(text, "JIRA")
and contains("?", status)
group by file.name
```


---

_Work hard, track progress! 💪 → [[Fitness Quest/Daily Logs/<% tp.file.title %>]]_
