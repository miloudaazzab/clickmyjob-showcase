# ClickMyJob

**A job application platform that writes a separate email for each company and sends it from the applicant's own Gmail.**

[Open the live site](https://clickmyjob.com/en)

![ClickMyJob home page](screenshots/home.jpg)

## The problem

People looking for a job or an Ausbildung in Germany often contact many companies. Writing, sending and tracking each application by hand takes hours, and copying the same text to everyone gives weak results.

## The solution

1. The user picks a sector and, if they want, a city.
2. AI writes a personal email in German for each company, with the CV attached.
3. The emails go out from the user's Gmail on the schedule they choose, and replies arrive in their inbox.

![ClickMyJob features](screenshots/features.jpg)

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#E3F1EF','primaryTextColor':'#10273A','primaryBorderColor':'#1B5560','lineColor':'#5B8F95','clusterBkg':'#F4F8F8','clusterBorder':'#A9C9C6','titleColor':'#10273A','edgeLabelBackground':'#E3F1EF'}}}%%
flowchart TB
  subgraph P[Prepare]
    direction LR
    A[Company list] --> B[AI writes one<br/>email per company] --> C[User reviews]
  end
  subgraph S[Send]
    direction LR
    D[Schedule and<br/>daily limit] --> E[Sent from<br/>user's Gmail] --> F[Replies tracked]
  end
  P --> S
```

## Main features

- Company lists from Google Sheets, Google Drive, CSV or Excel
- A different email for each company
- Schedule with days, hours, time zone and interval
- No repeated sending to the same company from the same user
- Reply tracking and clear alerts when a connection needs attention
- Credit system and admin dashboard
- Arabic, English, German and French interface

## Decisions that mattered

- **Safe account linking.** Users connect through Google's official page. The app never asks for a Gmail password.
- **The user controls the pace.** Daily limits and intervals are set by the user.
- **Fair credits.** Points are used only for emails actually sent.
- **An honest promise.** The product delivers applications; it does not promise a job.

## Running it day to day

More than 350 people have signed up since the launch in December 2026. To keep the platform stable, n8n workflows watch for problems, notify me, and fix some recoverable errors automatically.

## Built with

Next.js · React · Supabase (PostgreSQL) · n8n · Google OAuth · Gmail, Sheets and Drive integrations · LLM text generation

## My role

Founder. I define the product, user flow, data model, automation and pricing, and I test and run the platform. Development is done with AI coding tools under my direction.

## Source code

ClickMyJob is a commercial product, so the source code is private. This repository is a case study only.

**Need something similar for your business?** Write to [hello@brandscapestudio.com](mailto:hello@brandscapestudio.com?subject=Project%20request) or see [my other work](https://github.com/miloudaazzab).
