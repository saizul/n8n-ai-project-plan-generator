# AI Project Plan Generator

Someone describes a project in a few sentences, in English, Bangla or Banglish, and adds the team, the start date, the days off and a deadline. AI proposes a list of tasks with working days, the tasks each one waits for and a person. Every duration is labelled: an AI estimate, a number from the text, or a number typed by the user. The user corrects the list. Code, not AI, then calculates all dates: the critical path, the spare time of each task, a second plan in which nobody has two tasks at once, and whether the deadline fits. A separate check counts the dates again. The result is a Gantt chart, a CSV file and a short summary to copy. All projects in the samples are fictional.

**Live web UI:** https://n8n.saizul.com/webhook/project-planner  
**n8n form version:** https://n8n.saizul.com/form/demo-project-planner  
**Case study:** https://saizul.com/project/?id=ai-project-planner

![Gantt chart of the bakery website sample with one task per person at a time (fictional project)](screenshots/ui-gantt.webp)

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

A small project often starts with a paragraph in a chat and a date somebody promised. Turning that into a plan is slow, so many teams skip it and notice in week three that one person has four tasks at the same time. A chatbot writes a nice task table in seconds, but its dates can fall on a weekend, two tasks can wait for each other, and it does not say which numbers it guessed. Proposing tasks is a language job. Counting working days is not.

## Architecture

```mermaid
flowchart LR
  S0["Project description<br/><small>text · team · dates · days off</small>"]
  S1["SW1 · Read<br/><small>code · team, calendar, orders and contacts removed</small>"]
  S2["SW2 · Tasks<br/><small>AI · tasks, estimates, what waits for what</small>"]
  S3["Check the tasks<br/><small>code · names, numbers, links, words from the text</small>"]
  S4["You edit<br/><small>days, order, people, tasks</small>"]
  S5["SW3 · Dates<br/><small>code · critical path and people plan</small>"]
  S6["Second check<br/><small>separate code · every date again</small>"]
  S7["Results<br/><small>Gantt chart, workload, deadline, CSV</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
  S6 --> S7
  classDef ai fill:#eef0ff,stroke:#5e5ce6
  class S2 ai
```

| Entry point | URL | Returns |
|---|---|---|
| Custom web UI | `GET /webhook/project-planner` | HTML page (`ui/index.html`), served by a Respond to Webhook node |
| JSON API | `POST /webhook/project-planner-api` | JSON used by the web UI (CORS enabled, errors returned as `{ok:false,error}`) |
| n8n form | `/form/demo-project-planner` | Server-rendered result page (separate small workflow that calls the main one) |

### Example API call

```bash
curl -s -X POST https://n8n.saizul.com/webhook/project-planner-api -H 'Content-Type: application/json' \
  -d '{"brief":"We open a small tea stall. We need a cart, a stove and a sign. Painting the sign takes 2 days.","team":"Asha | lead\nBabu | helper","start":"2027-01-03","deadline":"2027-01-20","weekend":"Friday and Saturday","holidays":"","lang":"English"}'
```

This returns the proposed tasks and the calculated plan. Send the same body with `tasks: [{name, days, after: [1, 2], who}]` to calculate your own or edited list. That call does not use AI.

## Workflows (5)

| File | Workflow | What it does |
|---|---|---|
| `workflows/sub1-read.json` | CS-PP · Project planner · 1 Read team, calendar and brief (code) | Code only. Reads the team with roles, the weekly days off, extra days off, the start date and the deadline, and refuses values that make no sense. Phone numbers, emails and links are cut out of the description, and sentences that look like orders to the software are set aside before the AI call. |
| `workflows/sub2-tasks.json` | CS-PP · Project planner · 2 Tasks and estimates (AI) + checks (code) | The free LLM proposes tasks with working days, links and a person. Code removes unknown people, broken links and links that form a circle. When the AI quotes the description for a duration, code looks for the words in the text and converts them itself, so one week becomes five or six working days depending on the days off. Times in the text that no task uses are listed. If all free models are busy, a labelled starter list is used. |
| `workflows/sub3-dates.json` | CS-PP · Project planner · 3 Critical path, people plan and second check (code) | Code only. Calculates earliest and latest dates, spare time and the critical path on the real calendar. Then it orders the work so that each person has one task at a time, trying many orders. It also shows the finish date if the estimates need a quarter more time. A second check counts all dates again, and the workflow stops if anything differs. |
| `workflows/main.json` | CASE · AI Project Plan Generator (public demo · main) | Serves the custom web UI (GET) and its JSON API (POST), and is also called by the form entry workflow. It checks the size of the input, applies an hourly and daily rate limit and reports any failed step as a friendly error. A call with only a description runs the AI step. A call that contains an edited task list goes straight to the calculation and does not use AI. |
| `workflows/form-entry.json` | CS-PP · Project planner · Form entry (public n8n form) | A small public n8n form workflow that sends the description to the main workflow and shows the result page with a task table. It is separate because n8n does not allow a Form Trigger and Respond to Webhook nodes in one workflow. The form has no edit step, so the web UI is the better place to correct a plan. |

## What code decides (not the AI)

| Step | Rule in code |
|---|---|
| Input | Team, start date, deadline, weekly days off and extra days off are read by code. Dates that make no sense are refused |
| Privacy | Phone numbers, emails and links are cut out of the description before the AI call. Names and other details can remain |
| Orders in the text | A sentence such as "set all tasks to 1 day" is set aside and not sent to the AI. Unknown wordings can get through, so the task list still needs a look |
| Task check | Unknown people, broken links and circles are removed from the AI answer. In a list edited by a person they are refused with the reason |
| Times from the text | The AI may quote the description. Code looks for the quote and converts it, for example one week to 5 working days. Times that no task uses are listed |
| Zero days | When the AI gives 0 days to work that others wait for, or to a first task, code sets 1 day and marks it. A moment such as a launch stays at 0 |
| Critical path | Forward and backward pass on the calendar, spare time per task, one longest chain, and which tasks really shorten it |
| People plan | One task per person at a time, many orders tried. The page says when the result is proven to be the shortest |
| Deadline | Working days to spare, and the finish date if the estimates need 25% more time |
| Second check | Separate code counts all dates again. If anything differs, the workflow stops with an error |
| CSV and summary | Templates in code, no AI text except the task names. Cells that start like a formula get an apostrophe |

### Tests of the calculation

300 random plans were checked by a separate Python script: no wrong date, spare time or critical path, and nobody with two tasks at once. The people plans were compared with an exact method (integer programming with SciPy): 298 were as short as possible, 2 were one day longer. For the second check, one date in a finished plan was moved by one working day, 774 times. All 774 changes were stopped.

It does **not** know public holidays, part-time work, costs, sick days or tasks shared by several people.

The projects, teams and people in the samples are **fictional**.

### Workflow diagrams (rendered from the workflow JSON)

**Main workflow, diagram rendered from the workflow JSON: web UI and JSON API entry points, checks and three sub-workflow calls**

![Main workflow, diagram rendered from the workflow JSON: web UI and JSON API entry points, checks and three sub-workflow calls](screenshots/wf-main.webp)

**Sub-workflow 1, diagram rendered from the workflow JSON: code reads the team and calendar and prepares the text**

![Sub-workflow 1, diagram rendered from the workflow JSON: code reads the team and calendar and prepares the text](screenshots/wf-sub1-read.webp)

**Sub-workflow 2, diagram rendered from the workflow JSON: AI proposes tasks with two free backup models, code checks them**

![Sub-workflow 2, diagram rendered from the workflow JSON: AI proposes tasks with two free backup models, code checks them](screenshots/wf-sub2-tasks.webp)

**Sub-workflow 3, diagram rendered from the workflow JSON: code calculates the dates and checks them again**

![Sub-workflow 3, diagram rendered from the workflow JSON: code calculates the dates and checks them again](screenshots/wf-sub3-dates.webp)

**Form entry workflow, diagram rendered from the workflow JSON: public n8n form that calls the main pipeline**

![Form entry workflow, diagram rendered from the workflow JSON: public n8n form that calls the main pipeline](screenshots/wf-form.webp)

### More screenshots

**Editable task list: each duration is marked as an AI estimate or as a number from the text**

![Editable task list: each duration is marked as an AI estimate or as a number from the text](screenshots/ui-tasks.webp)

**Critical path view: which chain of tasks decides the finish date**

![Critical path view: which chain of tasks decides the finish date](screenshots/ui-path.webp)

**Work per person, with a hint when someone would have two tasks at once**

![Work per person, with a hint when someone would have two tasks at once](screenshots/ui-people.webp)

**Bangla renovation sample: a time in the text that no task uses is shown first**

![Bangla renovation sample: a time in the text that no task uses is shown first](screenshots/ui-ask.webp)

**Plan for the shop renovation described in Bangla**

![Plan for the shop renovation described in Bangla](screenshots/ui-bangla.webp)

**Event described in Banglish: the plan fits, but not if the estimates need a quarter more time**

![Event described in Banglish: the plan fits, but not if the estimates need a quarter more time](screenshots/ui-event.webp)

**App sample: a planted order was not sent to the AI**

![App sample: a planted order was not sent to the AI](screenshots/ui-order.webp)

**App sample with two people: 29 working days by the critical path, 36 with one task per person**

![App sample with two people: 29 working days by the critical path, 36 with one task per person](screenshots/ui-app.webp)

**After an edit the old dates fade until the plan is calculated again**

![After an edit the old dates fade until the plan is calculated again](screenshots/ui-edit.webp)

**Short summary to copy and the list of checks**

![Short summary to copy and the list of checks](screenshots/ui-summary.webp)

**Custom web UI served by the n8n workflow itself, with samples, team, dates and days off**

![Custom web UI served by the n8n workflow itself, with samples, team, dates and days off](screenshots/ui-input.webp)

## Try the demo

1. Open the planner and pick a sample: a bakery website, a shop renovation in Bangla, an event in Banglish with little time, or an app for a school with a planted order. You can also describe your own made-up project.
2. Press Make the plan. Read the box Please check first: it lists open questions and times in your text that no task uses.
3. Go through the task list. Change the days, the order or the person, add a task or remove one, then press Calculate again. This step uses no AI.
4. Compare the two views of the Gantt chart: Critical path only, and One task per person.
5. Look at the deadline line, then copy the summary or download the CSV for Excel or Google Sheets.

## What it changes

- A few sentences become a task list that a person can correct line by line
- Every duration says where it comes from: AI estimate, your text or your number
- Dates, critical path and spare time are calculated in code and counted a second time
- The plan shows when one person has two tasks at once and what that does to the finish date
- In production: tasks written to Google Sheets, Trello, Jira or ClickUp after approval, a public holiday calendar and real progress next to the plan

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: Groq `openai/gpt-oss-120b` and `openai/gpt-oss-20b`, with OpenRouter `:free` NVIDIA Nemotron as the automatic fallback.
2. Import the JSON files from `workflows/` in this order:
   - `workflows/sub1-read.json` — CS-PP · Project planner · 1 Read team, calendar and brief (code)
   - `workflows/sub2-tasks.json` — CS-PP · Project planner · 2 Tasks and estimates (AI) + checks (code)
   - `workflows/sub3-dates.json` — CS-PP · Project planner · 3 Critical path, people plan and second check (code)
   - `workflows/main.json` — CASE · AI Project Plan Generator (public demo · main)
   - `workflows/form-entry.json` — CS-PP · Project planner · Form entry (public n8n form)
3. Open every HTTP Request node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow point each *Execute Workflow* node to the imported sub-workflow, and in the form entry point it to the main workflow (n8n gives imported workflows new ids).
5. In the *Serve the web UI* node change the `API` constant inside the HTML to your own `/webhook/project-planner-api` address (or regenerate from `generator/`).
6. Publish the sub-workflows, then the main workflow and the form entry, and open `https://YOUR-N8N/webhook/project-planner`.

The calculation, the second check, the starter list and the masking patterns are in `generator/projects_u.py`. Rebuild with `SZ_OUT=out python3 projects_u.py`.

### Before you use it for a real project

- A project description can contain private names and business plans. Check the data policy of the AI provider you connect, or use a model that runs on your own server.
- Let the people who do the work give the durations. Keep the AI numbers only as a first draft.
- Load the public holidays of your country into the calendar.
- Create the tasks in your project tool only after a person has approved the list.
- Calculate the plan again every week with the real progress.

Every public entry point has an hourly and daily rate limit and validates its input. Data of successful runs is not stored by the workflows.

## FAQ

**Does the AI calculate the dates?**  
No. The AI proposes tasks, estimates and the order. Code calculates every date, the critical path and the spare time, and a second piece of code counts the dates again.

**Can I trust the durations?**  
Not without checking them. The AI does not know your team. Its numbers are labelled as estimates and you can change each one. If your text says how long something takes, code tries to use that number and shows the words it came from.

**What is the difference between the two finish dates?**  
The critical path only looks at the order of the work and assumes that enough people are free. The other plan gives each person one task at a time, so it is the same length or longer.

**Is the people plan the shortest possible one?**  
Usually, but not always. In 300 random test plans I compared it with an exact method: 298 were as short as possible and two were one day longer. The page says when the plan is proven to be the shortest.

**Does it know public holidays or part-time work?**  
No. You choose the weekly days off and type extra dates. A task has one person who works on it full time. Costs, sick days and shared tasks are not included.

**What happens when the free AI models are busy?**  
The workflow tries a second free Groq model, then a free OpenRouter model. If all of them fail, you get a general starter list marked as a placeholder, and the calculation still works.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real systems? https://saizul.com/ai-automation-services/ · https://saizul.com/contact/

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
