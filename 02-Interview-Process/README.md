# 02 Interview Process

> **Know exactly what to expect at each stage of the APPHOX hiring process.**

---

## Table of Contents

- [Overview of the Hiring Process](#overview-of-the-hiring-process)
- [Stage 1: Application & Resume Screening](#stage-1-application--resume-screening)
- [Stage 2: Written Test](#stage-2-written-test)
- [Stage 3: Technical Interview – Round 1](#stage-3-technical-interview--round-1)
- [Stage 4: Technical Interview – Round 2](#stage-4-technical-interview--round-2)
- [Stage 5: HR Interview](#stage-5-hr-interview)
- [Typical Timeline](#typical-timeline)
- [What Interviewers Evaluate at Each Stage](#what-interviewers-evaluate-at-each-stage)
- [Common Reasons for Rejection](#common-reasons-for-rejection)
- [Interview Checklist](#interview-checklist)

---

## Overview of the Hiring Process

**Likely based on job description and industry standard for Trainee Engineer roles at similar companies.**

```mermaid
graph LR
    A[Application] --> B[Resume Screening]
    B --> C[Written Test]
    C --> D[Tech Round 1]
    D --> E[Tech Round 2]
    E --> F[HR Round]
    F --> G[Offer]
```

| Stage | Duration | Mode | Focus |
|-------|----------|------|-------|
| Application | 1-2 days | Online form + resume | Basic eligibility |
| Written Test | 60-90 mins | Online proctored | Aptitude + Coding + SQL |
| Tech Round 1 | 45-60 mins | Video call | Python, REST APIs, DB, coding |
| Tech Round 2 | 45-60 mins | Video call | AI/ML, GenAI, projects, system design |
| HR Round | 20-30 mins | Video call | Behavior, culture fit, expectations |

---

## Stage 1: Application & Resume Screening

### What Happens

- You apply through LinkedIn, company career page, or campus placement
- Recruiters review your resume against the job description
- Shortlisted candidates get the written test link

### What They Look For

- **Education**: BE/BTech in CS, IT, ECE (2024/2025/2026 batch)
- **Skills**: Python, JavaScript, TypeScript, SQL, Node.js
- **Projects**: Any AI/backend project is a big plus
- **Relevance**: Does your resume match the job description keywords?

### How to Pass This Stage

| Do | Don't |
|----|-------|
| Include exact skills from JD | Use generic "good communication skills" |
| Quantify project impact | Lie about technologies you don't know |
| Link to GitHub/portfolio | Submit a 4-page resume |
| Tailor resume to APPHOX | Use same resume for every job |

---

## Stage 2: Written Test

### What Happens

**Likely based on job description and industry standards:**

- Duration: **60-90 minutes**
- Format: **Online, proctored**
- Sections:

| Section | Questions | Time | Topics |
|---------|-----------|------|--------|
| Aptitude | 15-20 | 20 mins | Numerical, logical, verbal reasoning |
| Technical MCQs | 20-25 | 25 mins | Python, SQL, REST, OS, DBMS |
| Coding | 2-3 | 30 mins | Python/JS programming problems |
| SQL | 2-3 | 15 mins | Queries, joins, aggregation |

### Detailed Breakdown

#### Aptitude Section
- Number series, percentages, averages
- Logical puzzles, data sufficiency
- Reading comprehension (short passages)

#### Technical MCQs
- **Python**: Output prediction, error identification, code behavior
- **SQL**: Query output, join behavior, aggregate functions
- **REST APIs**: HTTP methods, status codes, JSON structure
- **General CS**: Time complexity, basic OS concepts

#### Coding Section
- **Easy-Medium** difficulty (LeetCode level)
- String manipulation, array problems
- Basic algorithms (sorting, searching)
- **Example**: Reverse a string, find duplicates, check palindrome

#### SQL Section
- Write SELECT queries with JOINs
- GROUP BY with HAVING
- Subqueries and CTEs
- Data manipulation (INSERT, UPDATE)

### Preparation Strategy

1. Practice 20 aptitude questions daily
2. Solve 30 Python output/debugging questions
3. Do 10 SQL queries with joins
4. Solve 5 LeetCode Easy problems
5. Review HTTP status codes and REST concepts

---

## Stage 3: Technical Interview – Round 1

### What Happens

- **Duration**: 45-60 minutes
- **Mode**: Video call (Zoom/Google Meet)
- **Panel**: 1-2 engineers (Senior/Tech Lead)

### Topics Covered

| Topic | Weight | What They Ask |
|-------|--------|---------------|
| Python | 30% | Coding, OOP, data structures, output questions |
| REST APIs | 20% | Design an API, explain HTTP methods, status codes |
| SQL/PostgreSQL | 20% | Write queries, explain joins, normalization |
| JavaScript/Node.js | 15% | Basics, async/await, callbacks |
| Git | 5% | Commands, branching, merge conflicts |
| JSON | 10% | Parsing, structure, working with APIs |

### Typical Flow

```mermaid
sequenceDiagram
    participant I as Interviewer
    participant C as Candidate
    I->>C: Tell me about yourself
    C->>I: Introduction (2 mins)
    I->>C: Python coding question
    C->>I: Solve + explain approach
    I->>C: Follow-up questions on solution
    C->>I: Explain trade-offs
    I->>C: API design question
    C->>I: Design + explain endpoints
    I->>C: SQL query question
    C->>I: Write query
    I->>C: Do you have questions?
    C->>I: Ask 2-3 questions
```

### What They Evaluate

| Criteria | Weight | What They Want |
|----------|--------|----------------|
| Coding ability | 35% | Clean, working code with edge cases |
| Problem-solving | 25% | Logical approach, breaking down problems |
| Communication | 20% | Explaining thought process clearly |
| Technical knowledge | 20% | Correct concepts, no major gaps |

### Common Pitfalls

- Jumping into coding without understanding the problem
- Not handling edge cases (empty input, null values)
- Writing messy/unreadable code
- Getting stuck and not asking for hints
- Not explaining your approach verbally

---

## Stage 4: Technical Interview – Round 2

### What Happens

- **Duration**: 45-60 minutes
- **Mode**: Video call
- **Panel**: Tech Lead / Engineering Manager

### Topics Covered

| Topic | Weight | What They Ask |
|-------|--------|---------------|
| AI/ML Basics | 20% | Supervised vs unsupervised, overfitting |
| GenAI | 25% | LLMs, prompt engineering, RAG, agents |
| Project Discussion | 25% | Deep dive into your projects |
| System Design | 15% | Basic design of a chatbot/API system |
| Problem Solving | 15% | Scenario-based, open-ended problems |

### Typical Flow

```mermaid
sequenceDiagram
    participant I as Interviewer
    participant C as Candidate
    I->>C: Tell me about a project
    C->>I: Explain project (architecture, tech stack)
    I->>C: Why did you choose that approach?
    C->>I: Justify decisions
    I->>C: How would you scale this?
    C->>I: Discuss improvements
    I->>C: GenAI question (e.g., how RAG works)
    C->>I: Explain concepts with examples
    I->>C: Scenario: Build a chatbot for ERP
    C->>I: Design approach
    I->>C: Any questions?
    C->>I: Ask insightful questions
```

### What They Evaluate

| Criteria | Weight | What They Want |
|----------|--------|----------------|
| Project depth | 30% | Did you actually build it? |
| AI knowledge | 25% | Understanding not memorization |
| Architecture thinking | 20% | Can you design systems? |
| Communication | 15% | Explaining complex ideas simply |
| Passion & curiosity | 10% | Do you care about technology? |

---

## Stage 5: HR Interview

### What Happens

- **Duration**: 20-30 minutes
- **Mode**: Video call or phone
- **Panel**: HR Manager

### Topics Covered

| Topic | Weight | What They Ask |
|-------|--------|---------------|
| Motivation | 25% | Why APPHOX? Why this role? |
| Behavioral | 30% | Teamwork, conflict, learning |
| Career Goals | 15% | 5-year plan, growth expectations |
| Practicalities | 20% | Joining date, location, salary |
| Culture Fit | 10% | Values, work style |

### What They Evaluate

| Criteria | What They Want |
|----------|----------------|
| Enthusiasm | Genuine excitement about APPHOX |
| Stability | Will you stay long-term? |
| Culture fit | Do your values align? |
| Communication | Can you express yourself clearly? |
| Realistic expectations | Do you understand the role? |

---

## Typical Timeline

| Stage | Time | Notes |
|-------|------|-------|
| Application | Day 1 | Submit resume |
| Resume screening | Day 1-3 | Automated + manual review |
| Written test | Day 5-7 | Scheduled after screening |
| Tech Round 1 | Day 8-12 | Within a week of test |
| Tech Round 2 | Day 12-16 | Usually next day or within 2 days |
| HR Round | Day 16-18 | After tech rounds |
| Offer | Day 18-22 | After HR approval |

**Total**: 2-3 weeks from application to offer.

---

## What Interviewers Evaluate at Each Stage

```mermaid
graph TD
    subgraph "Round 1 Focus"
        A1[Technical Fundamentals]
        A2[Coding Ability]
        A3[Problem Solving]
    end
    subgraph "Round 2 Focus"
        B1[AI/ML Knowledge]
        B2[Project Depth]
        B3[System Thinking]
    end
    subgraph "HR Focus"
        C1[Culture Fit]
        C2[Motivation]
        C3[Communication]
    end
    A1 --> B1
    A2 --> B2
    A3 --> B3
    B1 --> C1
    B2 --> C2
    B3 --> C3
```

---

## Common Reasons for Rejection

| Stage | Common Reason |
|-------|---------------|
| Resume | No relevant skills, poorly formatted, missing keywords |
| Written Test | Low aptitude score, coding section incomplete |
| Tech Round 1 | Can't write basic code, weak fundamentals |
| Tech Round 2 | Can't explain projects, weak AI knowledge |
| HR | Unrealistic expectations, poor communication, disinterest |

---

## Interview Checklist

### Before Written Test

- [ ] Practice 20 aptitude questions
- [ ] Review Python basics (data types, loops, functions)
- [ ] Write 10 SQL queries
- [ ] Solve 5 LeetCode Easy problems
- [ ] Review HTTP methods and status codes

### Before Tech Round 1

- [ ] Practice coding on whiteboard/notepad
- [ ] Review OOP concepts with code examples
- [ ] Practice explaining your thought process
- [ ] Prepare for API design questions
- [ ] Review Git commands

### Before Tech Round 2

- [ ] Deeply review your projects (2-3 projects)
- [ ] Study AI/ML fundamentals
- [ ] Understand GenAI concepts (LLMs, RAG, agents)
- [ ] Practice system design for small systems
- [ ] Prepare questions for interviewer

### Before HR Round

- [ ] Prepare "Why APPHOX?" answer
- [ ] Prepare behavioral examples (STAR format)
- [ ] Think about salary expectations
- [ ] Prepare questions for HR
- [ ] Confirm joining timeline

---

## Cross-Links

- Previous → [01 Company Research](../01-Company-Research/README.md)
- Next → [03 Interview Strategy](../03-Interview-Strategy/README.md)
- Back to → [README](../README.md)

---

## Summary

The APPHOX interview process has 4 stages: Written Test → Tech Round 1 → Tech Round 2 → HR Round. Each stage evaluates different skills. Tech Round 1 focuses on coding and fundamentals. Tech Round 2 focuses on AI knowledge and projects. HR evaluates culture fit and motivation. Prepare specifically for each stage.
