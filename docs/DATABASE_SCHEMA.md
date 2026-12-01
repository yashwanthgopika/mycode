# LEARNFLOW — Database Schema (MongoDB / Mongoose)

All collections: `timestamps: true` unless noted. `userId`/`courseId` are `ObjectId` refs. Every user-owned query is filtered by `req.user.id`.

| Model | Fields (type, rules) | Indexes / constraints |
|---|---|---|
| **User** | name (2-80), email (lowercase, valid), passwordHash, university, department, yearOfStudy (1-8), avatar (preset key string, not upload), bio (<=500), dailyStudyGoal (minutes, 15-720, default 120), timezone (default Asia/Kolkata), notificationPrefs {assignments, deadlines, study, courses, achievements, feedback: Boolean}, resetTokenHash, resetTokenExpires | unique `email` |
| **Course** | title, description, category (enum 7), instructor, thumbnail (preset key), objectives[], resources[{title,url}], modules[{_id,title,order}], duration (minutes), createdAt | text index on title+description; index `category` |
| **Lesson** | courseId, moduleId, title, content (plain text/markdown-lite, rendered via safe DOM), duration, order, resources[] | unique `(courseId, order)`; index `courseId` |
| **Enrollment** | userId, courseId, progress (0-100, derived), completedLessons (count), enrolledAt, lastAccessed, completedAt | unique `(userId, courseId)` |
| **LessonProgress** | userId, courseId, lessonId, completed, completedAt | unique `(userId, lessonId)`; index `(userId, courseId)` |
| **Assignment** | userId, courseId (optional), title, description, dueDate, priority (low/medium/high), status (pending/in_progress/submitted/completed), submission {answer (<=10000), submittedAt}, marks (0-100, nullable), feedback | index `(userId, status)`, `(userId, dueDate)` |
| **StudySession** | userId, courseId (optional), title, date (Date, start of day UTC), startTime ("HH:mm"), duration (min), notes, status (planned/completed/skipped), completedAt | index `(userId, date)` |
| **LearningActivity** | userId, type (lesson_completed, study_session, assignment_submitted, course_started, course_completed, achievement, note_created), courseId, relatedId, description, minutes (for study time), timestamp | index `(userId, timestamp)`, `(userId, type)` |
| **Goal** | userId, title, type (daily/weekly/monthly), metric (study_minutes, lessons, assignments, courses), target, currentProgress, deadline, status (active/completed/expired) | index `(userId, status)` |
| **Note** | userId, courseId, title, content, tags[] (max 10, each <=30), category | text index title+content+tags; index `(userId, updatedAt)` |
| **Notification** | userId, title, message, type (assignment, deadline, study, course, achievement, feedback), isRead, relatedId, createdAt | index `(userId, isRead, createdAt)`; optional TTL 90 days |
| **Achievement** | userId, achievementType (key), title, description, unlockedAt (null until earned), progress (0-100) | unique `(userId, achievementType)` |

## Derivations (never stored as hardcoded numbers)
- Enrollment.progress = round(completedLessons / totalLessons * 100); recomputed on lesson completion.
- Assignment "overdue" = dueDate < now and status in {pending, in_progress}; computed on read.
- Streak = consecutive days (user timezone) with >=1 LearningActivity, ending today or yesterday.
- Study hours = sum of `minutes` on completed StudySession/activity records.

## Achievement catalogue (type -> rule)
first_lesson (1 lesson), first_course (1 enrollment), first_assignment (1 submission), study_5h (300 min), lessons_10, streak_7, streak_30, course_completion (1 completed), learning_champion (all others unlocked). Evaluated server-side after each qualifying action.

## Seed strategy
`npm run seed` upserts by natural keys (course title, user email, `(userId,title)` for assignments etc.). Seed user `prem@learnflow.dev` is flagged `isSeed: true`; password comes from `SEED_USER_PASSWORD` env var (never committed). `npm run seed:reset` deletes only `isSeed` data and asks for confirmation.
