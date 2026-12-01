# Mergington High School Activities

A super simple website application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities

## Difficulty tracks

Use the sidebar's difficulty filter to choose **Beginner**, **Intermediate**, or
**Advanced** activities. **All** shows only activities with no specified
difficulty, which are open to every level. Difficulty works together with the
category, day, time, and search filters.

Activity records can optionally include a `difficulty` field set to `"Beginner"`,
`"Intermediate"`, or `"Advanced"`. Omit the field (or set it to `null`) for
activities open to all levels; these cards do not show a difficulty label.
Existing activities remain open to all levels unless a difficulty is assigned.

The API supports `GET /activities?difficulty=Beginner` (also `Intermediate` and
`Advanced`) and `GET /activities?difficulty=All` for activities without a specified
level. Omitting the query parameter returns activities of every difficulty.

## Development Guide

For detailed setup and development instructions, please refer to our [Development Guide](../docs/how-to-develop.md).
