<a href="https://lukipigna.github.io/argeninta-case-study/"><img src="cover.svg" width="100%" alt="ArgenINTA. A case file goes from request to case file, departments, approval and payment. 150 users and 400 case files so far. Follow a case file."></a>

# ArgenINTA: case files and approvals

A web platform that replaced a paper-and-email workflow at an agricultural research foundation in Argentina. External organizations send purchases, advances and expense reports. Each request becomes a numbered case file and moves through the internal departments until it is paid.

**[Follow a case file from request to payment](https://lukipigna.github.io/argeninta-case-study/)**, an interactive walkthrough that takes about a minute. Its names, amounts and rules are invented.

> The source code, the real screens and the data are private. This repository explains the system and does not contain it.

## Where it stands

| Users | 150 |
|:---|:---|
| **Case files** | 400 so far |
| **Status** | In production, after a pilot of about five months with staff |
| **Contract** | Fixed-price build plus a monthly maintenance retainer |
| **Latency** | About 26% lower from Argentina, after moving the database to a closer region |

## The path of a case file

- **A form for each type of request.** Forms are dynamic: a purchase does not ask for the same things as an expense report.
- **An LLM does the typing.** It reads the attached PDF and pre-fills the form.
- **Two views of the same file.** External organizations and internal staff each see their own side of it.
- **Rules decide who signs off on what.**
- **Every step is written to an audit log** that cannot be changed afterwards.

## How it is built

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#f3f4f0"
    primaryBorderColor: "#b3301c"
    primaryTextColor: "#1b1816"
    lineColor: "#d4553f"
    useGradient: false
    dropShadow: "none"
    edgeLabelBackground: "#e6e6de"
    clusterBkg: "#e6e6de"
    clusterBorder: "#e6e6de"
    titleColor: "#1b1816"
---
flowchart TB
    U["External<br>organizations<br>and internal staff"] -->|"a view for each"| APP
    subgraph APP["Next.js app on Vercel"]
        direction LR
        F["Forms"] <-->|"PDF"| M["LLM<br>extraction"]
    end
    APP --> S[("Supabase<br>Postgres, Auth<br>and Storage")]
```

**Stack:** Next.js, React, TypeScript, Supabase (Postgres, Auth, Storage, RLS), Tailwind CSS, shadcn/ui and Vercel.

## Who built it

Lucas Pignataro and Manuel Corcos, at [Unit](https://teamunit.dev). We split every part of the work equally: the PDF extraction, the internal and external views, the rules, the audit log and the database migration.

[Portfolio](https://lucaspignataro.teamunit.dev) · [CV (PDF)](https://lucaspignataro.teamunit.dev/Lucas-Pignataro-CV.pdf) · [lucaspignataro@proton.me](mailto:lucaspignataro@proton.me)
