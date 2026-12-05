# Lena’s Homestead

_Final MVP Breakdown Document_

## 1. Product Overview

Lena’s Homestead is an AI-powered family companion application designed to help parents guide their children’s growth through daily activities.

The system turns everyday tasks such as learning, chores, and exercise into small quests and shared family moments.

Rather than replacing parenting decisions, the AI serves as a supportive guide that helps parents encourage healthy habits and meaningful interactions.

The product is designed around a family household model, where parents guide their children’s development through structured daily interactions.

## 2. Core Product Principles

The design of Lena’s Homestead follows three fundamental principles.

### Growth

Encourage children to develop skills through small daily tasks.

Examples include:

- learning exercises
- physical activity
- household responsibilities

### Connection

Encourage meaningful interaction between parents and children.

Examples include:

- shared activities
- family planning
- parent verification of achievements

### Consistency

Encourage long-term positive habits.

Examples include:

- daily quests
- streak tracking
- goal progress

## 3. Human-in-the-Loop AI Design

The system follows a human-in-the-loop model.

Instead of automated parenting systems, Lena’s Homestead ensures that parents remain in control.

System interaction model:

    AI suggests → Parent approves → Child participates

Parents always control:

- quest approval
- quest verification
- activity scheduling
- reward confirmation

The AI acts as a guide rather than an authority.

## 4. Core MVP Concept

The MVP focuses on two primary daily interaction loops.

1. Quest Flow
2. Family Activity Flow

These loops repeat each day and form the foundation of the user experience.

## 5. User Roles

### Parent

Parents manage and guide the system.

Responsibilities include:

- reviewing AI-generated quests
- approving daily quests
- verifying quest completion
- scheduling family activities
- monitoring child progress

### Child

Children interact with the system through:

- daily quests
- activity selection
- rewards
- streak progress

The experience is designed to feel like a playful adventure rather than a task list.

## 6. Flow 1 — Daily Quest System

The quest system encourages learning, exercise, and responsibility.

### Step 1 — AI Generates Quest Suggestions

The AI produces three suggested quests based on:

- child age
- previous activities
- preferences

Example quests:

- Learn three new words
- Run for five minutes
- Help set the dinner table

### Step 2 — Parent Approves Quests

Parents review the suggested quests and can:

- approve quests
- reject quests
- refresh suggestions

Approved quests are saved to the database.

### Step 3 — Child Receives Quests

The child opens the application and sees the approved quests.

The system retrieves quests from the database.

### Step 4 — Child Starts a Quest

When the child begins a quest:

    status → ongoing

This change is recorded in the database.

### Step 5 — Parent Verifies Completion

After completing the task, the parent confirms the result.

The system updates the quest status.

    status → completed

### Step 6 — Reward Distribution

Once completed:

- the child receives coins or seeds
- an event is recorded in the database

### Step 7 — Streak Tracking

Each day includes three quests.

If all quests are completed:

    streak +1

If not all quests are completed before the day ends:

    streak reset

Streak data is stored in the database.

## 7. Flow 2 — Family Activity System

The activity system promotes shared experiences between parents and children.

### Step 1 — AI Suggests Activities

The AI generates three possible activities based on:

- child preferences
- past interactions
- available time

Example suggestions:

- read a story together
- play a board game
- draw a picture together

### Step 2 — Child Selects an Activity

The child selects one activity from the suggestions.

The activity is recorded in the database.

### Step 3 — Parent Schedules the Activity

The parent receives a notification and enters their available time.

Example:

    6:30 PM – 7:30 PM

This schedule is stored in the database.

### Step 4 — Location Confirmation

For the MVP demo scenario, the activity takes place at home.

Therefore, no external location search is required.

### Step 5 — Activity Execution

When the activity begins:

- the parent starts the activity timer
- the child participates

### Step 6 — Activity Completion

After the activity ends, the parent confirms completion.

The activity record is updated.

### Step 7 — Rewards

When the activity is completed:

- the child receives rewards
- the event is recorded

## 8. Reward System

Children earn seeds or coins by completing quests and activities.

Rewards contribute to long-term goals.

Example goal:

- Save 100 coins for a birthday gift

Goals encourage children to learn saving habits and delayed gratification.

## 9. System Architecture

The MVP uses a lightweight architecture optimized for rapid development.

### Frontend
Next.js
React
TailwindCSS
Zustand

Responsibilities include:

- user interface
- Supabase queries
- activity timers

### Backend Services

The application uses Supabase for backend functionality.

Supabase provides:

- PostgreSQL database
- authentication
- CRUD API
- realtime updates

This removes the need for a traditional backend server.

### AI Services

AI is used only for reasoning tasks.

AI responsibilities include:

- quest generation
- activity suggestions
- preference learning
- advisor messages

The AI does not perform CRUD operations.

## 10. Database Structure

The system is structured around family households.

Key entities include:

- families
- parents
- children
- quests
- quest_streaks
- activities
- goals
- advisor_messages
- calendar_events
- child_preferences
- event_logs
- place_cache

Relationships:

    Family
     ├ Parents
     └ Children
          ├ Quests
          ├ Activities
          ├ Goals
          └ Streaks

This structure allows the AI to reason about the entire household context.

## 11. Interface Design Concept

The interface represents a cozy magical homestead where families grow together.

The system uses thematic metaphors:

| Feature | Theme |
|---|---|
| Quests | Adventures |
| Rewards | Seeds |
| Activities | Moments |
| Goals | Dreams |

The mascot Lena the Flower Nymph guides users through the experience.

## 12. Hackathon Demo Scenario

The demo scenario simulates a weekday evening.

Example situation:

- Wednesday evening
- Parent and child both free after 6:30 PM
- Activity takes place at home

Demo steps:

- Parent approves daily quests
- Child completes quests
- Child streak increases
- Child selects a family activity
- Parent schedules activity
- Activity occurs at home
- Rewards and event logs update

This scenario demonstrates both core flows working together.

## 13. MVP Scope

The MVP demonstrates the following capabilities:

- AI-generated quest suggestions
- parent quest approval
- child quest completion
- reward distribution
- streak tracking
- activity suggestions
- activity scheduling
- family activity completion

External integrations such as location services are optional for the MVP.

## 14. Future Development

Future improvements may include:

- deeper AI personalization
- automatic family schedule planning
- location-based activity suggestions
- expanded homestead world-building
- richer progress visualization

The long-term vision is to develop Lena into a long-term AI companion that grows with families over time.

### Final Summary

Lena’s Homestead demonstrates how AI can support families by transforming everyday routines into shared adventures.

Through the combination of daily quests and family activities, the system encourages growth, connection, and consistency in family life.

The AI serves as a gentle companion, guiding families while keeping parents in control of the experience.
