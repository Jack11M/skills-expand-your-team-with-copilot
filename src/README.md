# Mergington High School Activities

A website for exploring extracurricular activities at Mergington High School.
Students and teachers can browse activities; the registration controls are
intended for teachers.

## Features

- View activity descriptions, schedules, participants, and available spots
- Search activities and filter by category, difficulty, day, and time
- Switch between light and dark mode
- Log in as a teacher to register or unregister students

Activities can optionally have a `difficulty` field set to `Beginner`,
`Intermediate`, or `Advanced`. Activities without this field are open to all
levels. The difficulty filter's **All Levels** option shows only those
activities, while **Any Difficulty** shows activities regardless of level.

## Current limitations

- Newly created sample teacher accounts cannot log in: their passwords are
  stored using a different format from the one the login endpoint checks.
- Registration endpoints check only that a teacher username exists; they do
  not verify a login session. This is not suitable for protecting real data.

## Development Guide

The application requires a local MongoDB server and stores its data there.
For setup and development instructions, see the [Development Guide](../docs/how-to-develop.md).
