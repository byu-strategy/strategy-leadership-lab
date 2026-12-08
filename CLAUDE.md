# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this
repository.

## Project Overview

Quarto book for **Strategy Leadership Lab**, **STRAT 490R** (Section 2 in Fall 2026, Section 3 in Winter 2027, Canvas 40907), in the BYU Marriott
School of Business. 1.5 credits, letter graded, offered fall and winter. Taught by Scott Murff,
Strategy Program Director.

Enrollment is limited to the roughly 30 students who lead the Strategy Program and its four
clubs (MCA, PMA, CSA, WSA). The course is the coordination mechanism in the Strategy Program
operating model: 30 minutes of leadership development followed by a 45 minute project
roundtable, once a week.

STRAT 490R is a shared course number. Strategy Prototyping (`byu-strategy/strategy-prototyping`)
uses it, and AI Foundry (`byu-strategy/ai-foundry`) is cross-listed under it as STRAT 490R /
MBA 693R. This course is a separate section from both. That overlap is intentional, never
a typo to correct.

The site is student-facing. Structure follows `byu-strategy/product-management`.

## Build Commands

- **Preview during development**: `quarto preview`
- **Check installation**: `quarto --version`

**Never render locally.** The site auto-renders via GitHub Actions on push to main. See
`.github/workflows/publish.yml`. Output goes to `docs/`.

## Content Structure

```
index.qmd                 # Syllabus: structure, who is in the room, grading, credit vs pay
00-schedule.qmd           # Weekly session schedule
00-assessments.qmd        # Grading: 300 points, attendance, weekly updates, STRAT 326
01-operating-model.qmd    # Program structure, clubs, selection process, employee vs volunteer
90-resources.qmd          # Readings and links
```

Source for `01-operating-model.qmd` is `_materials/Strategy_Operating_Model.pdf`.

## Still Unset

The AI proficiency bar; the leadership development topics for sessions 2 to 12; BYU policy
boilerplate. These are marked TBD in the files. Do not invent them, ask.

Winter 2027 (Scott, 2026-12-08): Thursdays 11:00 AM to 12:15 PM, 14 sessions Jan 7 to Apr 8
(BYU 2027 academic calendar), room TBD. 300 points: attendance 14 x 10, weekly updates 14 x 10,
contribution to STRAT 326 (Soraya Cullimore) 20; AI Foundry leaders get contribution to the AI
Foundry (Scott) instead. Two 10-point extra-credit items. Weekly updates are Canvas graded
surveys written in the last 10 minutes of class, due Thursday 11:59 PM, 10% off per day, closed
after 7 days. No emails. Sarah Millett and Luke Stacey mark attendance in Canvas as TAs. Do not
publish an exceptions line for late updates; Scott handles those case by case. The Discussant
role was removed.

Fall 2026 ended with every student given an A, conditional on the end-of-semester survey.

The operating model PDF and the May 2026 announcement email name Mark Hansen as CSA advisor; Ben Lewis is correct.
The pay model is not settled (Scott, 2026-12-08), so `01-operating-model.qmd` describes roles and
reporting lines only. Do not add pay, hours, or employee counts until Scott confirms them.

The operating model PDF says the Lab is Pass/Fail. That is out of date: the course is letter
graded. Do not restore Pass/Fail from the PDF.

## Where Files Go

- Course source, rubrics, teaching notes: this repo, committed
- Anything naming a student (rosters, grades, nominations, add codes): `_private`, never git
- Heavy files and third-party PDFs: `_materials`, never git

`_private` and `_materials` are symlinks into OneDrive "3. Teaching" and are gitignored.

## House Style

- No em dashes anywhere in this repository
- Plain, factual prose. Scott adds the flourishes
- No dramatic or coaching language. Examples Scott rejected: "Follow the fire," "own the
  front of the room," "Get twenty-six busy people to think out loud." Say what the student
  does, when it is due, and how it is graded, and stop
