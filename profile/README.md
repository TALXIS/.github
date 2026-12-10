[![CLI](https://img.shields.io/nuget/v/TALXIS.CLI?label=CLI&color=purple)](https://www.nuget.org/packages/TALXIS.CLI) [![SDK](https://img.shields.io/nuget/v/TALXIS.DevKit.Build.Sdk?label=SDK&color=blue)](https://www.nuget.org/packages/TALXIS.DevKit.Build.Sdk) [![Controls](https://img.shields.io/nuget/v/TALXIS.Controls.FileExplorer.Package?label=Controls&color=green)](https://www.nuget.org/packages?q=TALXIS.Controls)

[![Docs](https://img.shields.io/badge/docs-talxis.com-blue)](https://docs.talxis.com) [![Discussions](https://img.shields.io/badge/ask-questions-orange)](https://github.com/TALXIS/community/discussions) [![Get started](https://img.shields.io/badge/get_started-lab-brightgreen)](https://github.com/TALXIS/lab)

**Where vibe-coded apps get serious.** Let your coding agent compose Power Platform apps and validate them locally, immediately, without a live Dataverse environment. For teams already on Power Platform, and for apps that have outgrown their app builder.

**Power Platform** is the industry standard for enterprise software. It gives you a **database**, **API**, **frontend**, **security** and **extensibility** from declarative metadata. Most business app features don't need to be coded from the ground up. Coding agents operate over a smaller footprint here, stay better focused, and you don't carry the weight of maintaining code that the platform already handles. You get governance, standardization and managed deployment of apps and agents at scale with significantly less vendor lock-in and unmanageable code.

**TALXIS** is the toolchain that ties it together:

- **[Frontend](https://github.com/TALXIS/base-controls)** - the pieces your agent composes a UI from, instead of generating thousands of lines into your repository: stable components designed to work together, used one by one or, soon, as the complete app host ready to deploy as a static web app
- **Backend (WIP private)** - a Dataverse-compatible backend that runs on your machine, in your data center, or with no connection at all
- **[Skills](https://github.com/TALXIS/skills)** - plugins that teach Claude Code and GitHub Copilot the workflow
- **[CLI](https://github.com/TALXIS/cli)** - `txc` and its MCP server: scaffolding, deployment, data access, schema management
- **[SDK](https://github.com/TALXIS/sdk)** - compile solutions from source with MSBuild, validate before deployment
- **[AgentBox](https://github.com/TALXIS/agentbox)** - pre-configured environments for coding agents
- **[TestKit](https://github.com/TALXIS/testkit)** - UI tests written in plain language
- **[Metadata](https://github.com/TALXIS/metadata)** - the solution framework as a library: Dataverse solutions loaded, layered and validated locally
- **[UBML](https://github.com/TALXIS/ubml)** - a notation that gives coding agents direction by describing what a business actually needs

**New here?** Take the [lab](https://github.com/TALXIS/lab): build a real app with your coding agent, step by step.

The goal is to shift focus from implementing unnecessary code to understanding the business and building the right things with minimum code and maintenance burden. Source files in git, CI that validates before anything touches an environment, and components you don't have to build from scratch.

Commercial support and services provided by [@NETWORG](https://www.networg.com). Priority support at [support.networg.com](https://support.networg.com).

<sub>Microsoft, Power Platform and Dataverse are trademarks of the Microsoft group of companies. TALXIS is an independent project and is not affiliated with or endorsed by Microsoft.</sub>
