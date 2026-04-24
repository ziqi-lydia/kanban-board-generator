
# kanban-board-generator

Generate visual Kanban boards from task lists, project briefs, or brainstormed ideas. Creates structured boards in Google Sheets with columns for To Do, In Progress, Review, and Done. Supports custom workflows, WIP limits, swimlanes, and priority color-coding.

## When to Use

Use when the user wants to:
- Create a Kanban board from a task list, project plan, or brainstorm
- Set up a project management board in Google Sheets
- Organize tasks visually by status columns
- Convert a meeting notes dump into an actionable board
- Generate Kanban board templates or examples for specific use cases (marketing, software dev, personal productivity, content calendar, hiring pipeline, event planning)

## Inputs Required

Ask the user for:
1. **Task source** 鈥� one of:
   - A pasted list of tasks
   - A project description (Sai will break it into tasks)
   - An existing Google Sheet or document to parse
   - A niche/use case (e.g. "marketing campaign", "sprint planning") for a template
2. **Board type** (optional, default: Standard 4-column):
   - Standard: To Do | In Progress | Review | Done
   - Software Dev: Backlog | To Do | In Progress | Code Review | QA | Done
   - Marketing: Ideas | Planning | Creating | Review | Published
   - Content Calendar: Ideation | Writing | Editing | Scheduled | Published
   - Hiring Pipeline: Applied | Phone Screen | Interview | Offer | Hired | Rejected
   - Custom: user defines their own column names
3. **Priority levels** (optional): High / Medium / Low
4. **Assignees** (optional): team member names
5. **Due dates** (optional): deadlines for tasks
6. **WIP limits** (optional): max tasks per column

## Workflow Steps

### Step 1: Parse or Generate Tasks

**If user provides a task list:**
- Parse each line/bullet as a separate task
- Detect implied priorities from language ("urgent", "ASAP", "nice to have", "when possible")
- Detect implied assignees from @mentions or "assigned to [name]"
- Detect implied due dates from date mentions

**If user provides a project description:**
- Break the project into 15-30 actionable tasks
- Group tasks into logical phases/epics
- Assign default priorities based on dependencies (blockers = High)
- Estimate relative complexity (S/M/L)

**If user asks for a template:**
- Generate a pre-populated example board for their use case
- Include 10-20 realistic example tasks with varied statuses
- Add sample assignees and due dates

### Step 2: Create Google Sheet Kanban Board

Create a new Google Sheet with the following structure:

**Sheet 1: "Kanban Board"**
- Row 1: Column headers (status columns) 鈥� bold, colored backgrounds
  - To Do: light blue (#DBEAFE)
  - In Progress: light yellow (#FEF3C7)
  - Review: light purple (#EDE9FE)
  - Done: light green (#D1FAE5)
- Each column is wide (250-300px equivalent)
- Tasks listed as rows under each status column
- Each task cell contains: Task name + priority tag + assignee + due date

**Sheet 2: "Task List" (structured data view)**
- Column A: Task ID (auto-numbered)
- Column B: Task Name
- Column C: Status (To Do / In Progress / Review / Done)
- Column D: Priority (High / Medium / Low)
- Column E: Assignee
- Column F: Due Date
- Column G: Epic / Category
- Column H: Complexity (S / M / L)
- Column I: Notes
- Column J: Created Date
- Column K: Completed Date

**Sheet 3: "WIP Dashboard" (if WIP limits set)**
- Summary row showing current count per column vs. limit
- Highlight columns exceeding WIP limit in red

### Step 3: Apply Visual Formatting

- **Priority color-coding in Task List sheet:**
  - High: red text or red left border (#EF4444)
  - Medium: orange text (#F59E0B)
  - Low: gray text (#9CA3AF)
- **Status color-coding:** match Kanban Board column colors
- **Overdue tasks:** highlight in pink (#FEE2E2) if past due date
- **Freeze header row** in all sheets
- **Auto-filter** enabled on Task List sheet

### Step 4: Generate Board Summary

Report to user:
- Total tasks created
- Breakdown by status column
- Breakdown by priority
- Tasks with due dates in the next 7 days
- Link to the Google Sheet

## Template Library

When user asks for "kanban board examples" or "kanban board template", offer these pre-built options:

### Marketing Campaign Board
Columns: Ideas | Planning | Creating | Review | Published
Sample tasks: Brand guidelines review, Social media calendar, Blog post draft, Email newsletter, Ad creative, Landing page copy, Influencer outreach, Analytics report

### Software Sprint Board
Columns: Backlog | To Do | In Development | Code Review | QA | Done
Sample tasks: User auth flow, API endpoint for search, Fix pagination bug, Database migration, Unit tests for cart, Deploy staging, Update API docs, Performance audit

### Personal Productivity Board
Columns: Inbox | This Week | Today | In Progress | Done
Sample tasks: Schedule dentist appointment, Review budget spreadsheet, Research vacation destinations, Organize photos, Read industry newsletter, Update LinkedIn profile, Meal prep for week

### Content Calendar Board
Columns: Ideation | Research | Writing | Editing | Scheduled | Published
Sample tasks: SEO keyword research, Interview subject matter expert, Draft blog post on [topic], Create social media graphics, Write email newsletter, Record podcast episode, Edit YouTube video script

### Hiring Pipeline Board
Columns: Applied | Screening | Phone Interview | On-Site | Offer | Hired | Rejected
Sample tasks: [Candidate Name] 鈥� Senior Engineer, [Candidate Name] 鈥� Product Designer, Schedule panel interview, Send coding assessment, Reference check, Draft offer letter, Onboarding prep

### Event Planning Board
Columns: Brainstorm | Planning | Vendor Confirmed | In Progress | Day-Of | Post-Event
Sample tasks: Book venue, Hire caterer, Design invitations, Set up registration page, Coordinate speakers, Arrange AV equipment, Plan seating chart, Post-event survey

## Quality Standards

- Every task must have a clear, actionable name (verb + object, e.g. "Draft blog post" not just "Blog post")
- Default board should have tasks distributed across columns (not all in To Do)
- Template boards should feel realistic 鈥� use plausible task names, not generic placeholders
- Always include the structured Task List sheet alongside the visual board
- WIP limits should be reasonable defaults (3-5 per In Progress column)
