# Weekly-Automated-Newsletter-2
Scalable AI-powered newsletter automation using n8n, PostgreSQL (Supabase), Gmail, and LLMs with intelligent news ranking, editorial approval, and subscriber delivery.
Scalable AI-Powered Newsletter Automation

A production-oriented newsletter automation system built with n8n, PostgreSQL/Supabase, Gmail, and large language models.

The system collects news from configurable RSS sources, evaluates article importance using a structured scoring rubric, generates an editorial newsletter, requests human approval, sends the approved edition to subscribers, and records delivery and error information in PostgreSQL.

Project note: The original version was created as a group capstone project and used Google Sheets as the main storage layer. This repository contains an independently developed extension created after the presentation to explore a more scalable and production-ready architecture.

Project Overview

The system automates the complete newsletter lifecycle:

Load active news sources from PostgreSQL.

Fetch recent RSS articles.

Clean and prepare article candidates.

Score each article using a transparent 100-point rubric.

Store selected stories in PostgreSQL.

Generate a structured newsletter using AI.

Render the newsletter as publishable HTML.

Request editorial approval by email.

Regenerate the newsletter when rejected.

Deliver the approved newsletter to active subscribers.

Log successful and failed deliveries.

Capture workflow errors in a centralized incident workflow.

Problem Statement

Manual newsletter production is time-consuming and difficult to scale. Editors must monitor multiple news sources, compare stories, decide which stories are important, remove duplicate information, write summaries, format the newsletter, request approval, send it, and track failures.

The original prototype automated many of these steps but relied on fixed workflow branches and Google Sheets. This version replaces that design with a modular, database-backed architecture.

Objectives

Automate news collection from multiple configurable sources.

Rank article importance using measurable criteria.

Prevent duplicate and low-quality stories from entering the newsletter.

Store articles and newsletter versions in PostgreSQL.

Require human approval before distribution.

Support rejection feedback and controlled revisions.

Send individual emails to active subscribers.

Record delivery status for every recipient.

Centralize workflow error handling.

Make the system easier to extend without rebuilding the workflow canvas.

System Architecture

flowchart TD
    A[Weekly Schedule] --> B[Load Active Sources]
    B --> C[Loop Through Sources]
    C --> D[Fetch RSS Feed]
    D --> E[Prepare Article Candidates]
    E --> F[AI Article Ranking]
    F --> G[Apply Deterministic Threshold]
    G --> H[Store Ranked Articles]
    H --> C
    C -->|Done| I[Finalize Newsletter Batch]
    I --> J[Newsletter Generation Workflow]

    J --> K[Load Selected Articles]
    K --> L[Build Editorial Context]
    L --> M[Generate Structured Newsletter]
    M --> N[Render Publishable HTML]
    N --> O[Save Draft Version]
    O --> P[Request Editorial Approval]
    P --> Q{Approved?}

    Q -->|Yes| R[Mark Approved]
    R --> S[Subscriber Delivery Workflow]

    Q -->|No| T[Capture Reviewer Feedback]
    T --> U[Increment Revision]
    U --> V{Revision Limit Reached?}
    V -->|No| M
    V -->|Yes| W[Escalate to Human Editor]

    S --> X[Load Active Subscribers]
    X --> Y[Loop Through Subscribers]
    Y --> Z[Send Individual Newsletter]
    Z --> AA[Log Successful or Failed Delivery]
    AA --> Y
    Y -->|Done| AB[Finalize Delivery Batch]

    AC[Error Trigger] --> AD[Store Raw Incident]
    AD --> AE[AI Error Analysis]
    AE --> AF[Store Structured Diagnosis]
    AF --> AG{Priority}
    AG -->|High/Critical| AH[Immediate Alert]
    AG -->|Medium| AI[Standard Notification]
    AG -->|Low| AJ[Log Only]

Workflow Overview

Workflow 1: News Ingestion and Ranking

Runs on a schedule.

Reads active sources from news_sources.

Processes sources in controlled batches.

Fetches RSS entries.

Filters invalid or old stories.

Scores each article.

Stores selected articles.

Finalizes the newsletter batch.

Calls Workflow 2.

Workflow 2: Newsletter Generation and Approval

Receives a batch_id from Workflow 1.

Loads selected articles.

Builds editorial context.

Produces structured newsletter JSON.

Converts the content into HTML.

Stores the draft version.

Sends an approval request.

Routes approved newsletters to Workflow 3.

Regenerates rejected drafts using reviewer feedback.

Workflow 3: Subscriber Delivery and Logging

Receives batch_id, subject, and newsletter_html.

Loads active subscribers.

Sends one email per subscriber.

Logs successful and failed deliveries.

Finalizes the delivery batch.

Workflow 4: Centralized Error Handling

Uses the n8n Error Trigger.

Records raw workflow errors.

Uses AI to explain the failure.

Suggests corrective action.

Assigns priority and confidence.

Sends alerts based on severity.

News Importance Scoring

Each candidate is evaluated using a fixed 100-point rubric.

Criterion

Maximum Score

Public impact

20

Economic or industry impact

20

National or regional significance

15

Urgency

15

Recency

10

Source credibility

10

Long-term consequences

10

Total

100

Recommended thresholds:

Final Score

Decision

70–100

Automatically selected

50–69

Human review required

0–49

Rejected

Example deterministic rule:

const score = Number($json.final_score || 0);

return [{
  json: {
    ...$json,
    selected: score >= 70,
    selection_status:
      score >= 70
        ? 'AUTO_SELECTED'
        : score >= 50
          ? 'REVIEW_REQUIRED'
          : 'REJECTED',
  },
}];

Technology Stack

n8n — workflow automation and orchestration.

Supabase PostgreSQL — central relational database.

Gmail — approval and newsletter delivery.

Mistral/OpenRouter — ranking, summarization, and troubleshooting.

RSS/Atom feeds — news ingestion.

JavaScript Code nodes — transformation and HTML rendering.

SQL — article, batch, subscriber, and delivery management.

Database Tables

news_sources

newsletter_batches

articles

newsletter_versions

subscribers

delivery_log

source_failures

incidents

Repository Structure

.
├── README.md
├── database_schema.sql
├── sample_environment_variables.txt
├── workflows/
│   ├── 01_scalable_news_ingestion_and_ranking.json
│   ├── 02_newsletter_assembly_approval_and_revision.json
│   ├── 03_subscriber_delivery_and_logging.json
│   └── 04_centralized_production_error_handler.json
├── docs/
│   ├── project-documentation.docx
│   └── screenshots/
│       ├── workflow-1.png
│       ├── workflow-2.png
│       ├── workflow-3.png
│       ├── database-tables.png
│       ├── subscribers-table.png
│       └── newsletter-output.png
└── LICENSE

Prerequisites

A local or hosted n8n instance.

A Supabase account.

Gmail connected to n8n.

Mistral and/or OpenRouter API credentials.

Git installed.

Valid RSS or Atom feeds.

Installation

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY

2. Create the database

Open Supabase:

SQL Editor → New Query

Paste and run database_schema.sql.

3. Add a news source

INSERT INTO public.news_sources
(
  source_id,
  source_name,
  feed_url,
  category,
  credibility_score,
  target_geography,
  lookback_days,
  max_candidates,
  active
)
VALUES
(
  'techcabal',
  'TechCabal',
  'https://techcabal.com/feed/',
  'Technology',
  8,
  'Africa',
  7,
  10,
  TRUE
);

4. Add a subscriber

INSERT INTO public.subscribers
(
  subscriber_id,
  email,
  display_name,
  frequency,
  active
)
VALUES
(
  'sub-001',
  'reader@example.com',
  'Test Reader',
  'weekly',
  TRUE
);

5. Connect Supabase to n8n

For local n8n, use the Supabase Session Pooler.

Supabase → Connect → Session Pooler → View Parameters

Create a Postgres credential in n8n:

n8n Field

Supabase Value

Host

Session Pooler host

Port

5432

Database

postgres

User

Pooler username

Password

Database password

SSL

Require

6. Import workflows

Import in this order:

04_centralized_production_error_handler.json

03_subscriber_delivery_and_logging.json

02_newsletter_assembly_approval_and_revision.json

01_scalable_news_ingestion_and_ranking.json

7. Connect credentials

Reconnect the following credentials in every applicable node:

PostgreSQL

Gmail

Mistral

OpenRouter

8. Configure sub-workflows

Workflow 1 calls Workflow 2.

Workflow 2 calls Workflow 3.

Workflows 1–3 use Workflow 4 as the error workflow.

9. Publish workflows

Publish in this order:

Error handler.

Subscriber delivery.

Newsletter generation and approval.

News ingestion and ranking.

Workflow Inputs

Workflow 1 passes:

{
  "batch_id": "batch-YYYYMMDD-HHMMSS"
}

Workflow 2 trigger:

batch_id: String

Workflow 3 trigger:

batch_id: String
subject: String
newsletter_html: String

Loop Wiring

For n8n Loop Over Items nodes:

loop → processing branch
done → finalization branch

The final processing node must connect back to the loop node.

Environment Variables

Example:

NEWSLETTER_APPROVER_EMAIL=editor@example.com
INCIDENT_ALERT_EMAIL=operations@example.com

Do not commit real secrets.

Testing

A successful end-to-end test should confirm:

Active sources are loaded.

RSS feeds are processed.

Articles receive scores.

Selected articles are saved.

A newsletter batch is created.

The newsletter is generated.

The approval email is sent.

Rejection triggers revision.

Approval triggers subscriber delivery.

Delivery results are logged.

Errors create incident records.

Security

Store secrets in n8n credentials.

Use SSL for PostgreSQL.

Enable Supabase RLS.

Avoid public anon policies.

Use a dedicated database role in production.

Send emails individually to protect recipient addresses.

Escape AI-generated HTML.

Keep human approval before distribution.

Never commit database passwords, service-role keys, or API keys.

Scalability Improvements

Compared with the original Google Sheets prototype, this version adds:

Configurable sources stored in PostgreSQL.

One article per database row.

SQL-based filtering and reporting.

Unique article identifiers.

Controlled source batching.

Deterministic scoring thresholds.

Newsletter revision history.

External subscriber management.

Individual delivery logging.

Centralized error handling.

Modular workflows.

Known Limitations

Some publishers do not provide valid RSS feeds.

AI-generated summaries still require editorial oversight.

Gmail has sending limits.

Source credibility scores are manually configured.

Very large workloads may require n8n queue mode.

Duplicate detection can be improved with semantic similarity.

Future Improvements

Subscriber registration and unsubscribe pages.

Category-based personalization.

Daily, weekly, and monthly editions.

Semantic duplicate detection.

Monitoring dashboard.

Link tracking and bounce handling.

Queue-based execution.

Source health monitoring.

Approval audit history.

Automated workflow and prompt tests.



Author Note

The original group project demonstrated the main newsletter automation concept. After the presentation, the system was independently extended to explore a more scalable architecture using PostgreSQL, SQL queries, modular workflows, measurable article ranking, subscriber delivery tracking, and centralized incident handling.

This repository contains the enhanced extension and is not the exact version originally presented by the group.

License

This project is intended for educational and portfolio purposes. Add an appropriate license, such as MIT, before public redistribution if all relevant contributors agree.
