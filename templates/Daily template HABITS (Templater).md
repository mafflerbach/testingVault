---
date: <% tp.file.title %>
type: daily-habits
work-page: "[[Dailies/<% tp.file.title %>]]"
steps: 0
steps-xp: 0
workout: none
workout-xp: 0
calories: 0
protein: 0
nutrition-xp: 0
water-ml: 0
water-xp: 0
sleep-xp: 0
supplements-xp: 0
selfcare-xp: 0
cleaning-xp: 0
screentime-xp: 0
morning-routine: false
morning-xp: 0
evening-routine: false
evening-xp: 0
planning-done: false
planning-xp: 0
fitness-xp: 0
habits-xp: 0
total-xp: 0
on-period: false
mood: 5
energy: 5
focus: 5
meditation: false
reading_15_min: false
ake_vitamins:
drink_water: false
screen-free_morning: false
wake_on_time: false
make_bed: false
check_schedule: false
healthy_breakfast: false
creative_time: false
skincare: false
nature_time: false
hobby_time: false
quality_family_time: false
dishes_done: false
kitchen_counter_wiped: false
bathroom: false
dusting: false
bedroom: false
wind_down: false
kitchen_cleaned: false
---

# 📅 Daily Habits Log - <% tp.file.title %>

> [!info] 💼 Work Page
> **Go to:** [[Dailies/<% tp.file.title %>]]
> For Jira tickets, timeblocks, and work output


**[[Fitness Quest/Dashboard|→ Full Dashboard]]**

```base
views:
  - type: cards
    name: 🏋️ XP
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - total-xp

```

## 🍽️ NUTRITION

```base
formulas:
  calories_total: breakfast_cal + lunch_cal + dinner_cal + snack_cal
  protein_total: breakfast_prot + lunch_prot + dinner_prot + snack_prot
views:
  - type: table
    name: 🏋️ meals
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - breakfast_cal
      - breakfast_prot
      - lunch_cal
      - lunch_prot
      - dinner_cal
      - dinner_prot
      - snack_cal
      - snack_prot
      - formula.protein_total
      - formula.calories_total
    sort:
      - property: breakfast_cal
        direction: DESC
      - property: date
        direction: DESC
    limit: 30

```


## 🎯 FITNESS TRACKING

```base
views:
  - type: table
    name: 🏋️ Fitness
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - steps
      - workout
      - 10_min_movement

```


### Nutrition Totals
```base
views:
  - type: table
    name: 🍎 Nutrition & Hydration
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - calories
      - protein
      - water-ml
      - healthy_breakfast
      - protein_shake
      - take_vitamins

```

## Sleep and Recovery
```base
views:
  - type: table
    name: 😴 Sleep & Recovery
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - sleep-time
      - sleep-hours
      - no_phone_1h_before_bed
      - wind_down


```

### 🧘 Self-Care

```base
views:
  - type: table
    name: 💆 Self-Care & Mindfulness
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - meditation
      - reading_15_min
      - journaling
      - creative_time
      - skincare
      - nature_time
      - hobby_time
      - quality_family_time
```


### 🏠 Household Quests
```base
views:
  - type: table
    name: 🧹 Home & Environment
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - dishes_done
      - kitchen_counter_wiped
      - laundry
      - 10-min_tidy
      - bathroom
      - vacuuming
      - dusting
      - bedroom
      - kitchen_cleaned

```

### 📱 Screen Time

```base
views:
  - type: table
    name: 📱 Digital Hygiene


    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - no_phone_during_meals
      - screen-free_morning
      - social_media_less_2h
```


### 🌅 Morning Routine

```base
views:
  - type: table
    name: 🌅 Routines
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - wake_on_time
      - make_bed
      - check_schedule
      - healthy_breakfast

```


### ⚖️ Mood & Health
```base
views:
  - type: table
    name: ⚖️ Mood & Health
    filters:
      and:
        - type == "daily-habits"
        - file.name == "<% tp.file.title %>"
    order:
      - date
      - weight
      - on-period
      - mood
      - energy
      - focus
      - prep_tomorrow
      - check_schedule

```


**[[Fitness Quest/Dashboard|← Dashboard]]** | **[[Dailies/<% tp.file.title %>|Work Page]]**

---

_Track • Reflect • Level Up! 💪_



