# alex-solovyev

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
> Shipping with AI agents around the clock -- human hours for thinking, machine hours for doing.
>
> Stats auto-updated by [aidevops](https://aidevops.sh).

<!-- STATS-START -->
## Work with AI

| Metric | Yesterday | Prior 7 Days | Prior 28 Days | Prior 365 Days |
| --- | ---: | ---: | ---: | ---: |
| Input activity (Linux) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 3.2h | 9.4h | 29.4h | 117.3h |
| Interactive AI generation | 0.6h | 17.1h | 100.3h | 382.6h |
| Worker-classified human attention | 0.0h | 2.8h | 62.4h | 161.0h |
| Worker/headless AI generation | 10.5h | 164.1h | 1481.5h | 2357.0h |
| Additive observed work | 14.3h | 193.3h | 1,672.2h | 3,009.6h |
| Interactive sessions | 5 | 34 | 447 | 907 |
| Worker sessions | 95 | 930 | 6,805 | 12,922 |

_Input activity from linux-input-activity; collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 69 days of local assistant session history (not extrapolated)._

_Assistant session sources: Antigravity CLI (agy), Claude Code, OpenCode, OpenCode 2._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 255,871 | 528K | 77.2M | 33,747.2M | 1,135.6M | 96.7% | 6,512 | 1,571.3h |
| claude-opus-5-5 | 11,784 | 24K | 3.8M | 1,634.9M | 41.6M | 97.5% | 259 | 53.6h |
| claude-opus-5 | 4,750 | 9K | 2.1M | 612.4M | 28.4M | 95.6% | 327 | 42.0h |
| claude-haiku-5-5 | 1,590 | 6K | 5.1M | 12.4M | 70.1M | 15.0% | 1,458 | 19.3h |
| gemini-4-neon | 866 | 15.6M | 912K | 167.8M | 0 | 91.5% | 15 | 3.3h |
| claude-fable-5-2 | 2 | 8 | 3K | 0 | 47K | 0.0% | 2 | 0.1h |
| **Total** | **274,863** | **16.2M** | **89.3M** | **36,174.9M** | **1,275.9M** | **96.6%** | **7,772** | **1,689.6h** |

_37,556.4M total tokens processed. 96.6% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 345,341 | 713K | 105.6M | 46,029.8M | 1,539.7M | 96.8% | 8,347 | 1,896.1h |
| gpt-6.1-sol | 141,165 | 377.2M | 28.5M | 14,038.3M | 0 | 97.4% | 3,284 | 522.3h |
| claude-opus-5-5 | 22,188 | 45K | 7.4M | 3,015.0M | 77.2M | 97.5% | 439 | 94.8h |
| gpt-6-astra | 17,686 | 25.6M | 2.7M | 2,441.4M | 0 | 99.0% | 19 | 102.5h |
| claude-opus-5 | 6,724 | 13K | 2.8M | 869.5M | 39.0M | 95.7% | 340 | 69.9h |
| gpt-6-luna | 2,745 | 47.3M | 2.0M | 162.5M | 0 | 77.5% | 563 | 7.3h |
| claude-haiku-5-5 | 2,334 | 9K | 8.3M | 14.9M | 107.9M | 12.2% | 2,132 | 30.5h |
| gemini-4-neon | 866 | 15.6M | 912K | 167.8M | 0 | 91.5% | 15 | 3.3h |
| gpt-6-sol | 389 | 512K | 46K | 55.8M | 0 | 99.1% | 1 | 2.4h |
| claude-sonnet-5 | 30 | 58 | 6K | 1.9M | 170K | 92.0% | 2 | 0.1h |
| claude-fable-5 | 21 | 42 | 4K | 1.1M | 66K | 94.5% | 1 | 0.1h |
| claude-fable-5-2 | 2 | 8 | 3K | 0 | 47K | 0.0% | 2 | 0.1h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **539,492** | **467.1M** | **158.6M** | **66,798.6M** | **1,764.2M** | **96.8%** | **13,715** | **2,729.5h** |

_69,188.8M total tokens processed. 96.8% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 273,926 | 37,367.8M | 538,555 | 69,000.2M | 13,696 |
| Antigravity CLI (agy) | 866 | 184.4M | 866 | 184.4M | 15 |
| OpenCode 2 | 46 | 2.7M | 46 | 2.7M | 2 |
| Claude Code | 25 | 1.3M | 25 | 1.3M | 2 |
| **Total** | **274,863** | **37,556.4M** | **539,492** | **69,188.8M** | **13,715** |

_Counts combine local harness logs across installed coding assistants (OpenCode, OpenCode 2, Antigravity, agy, Claude Code, Codex, Amp, Hermes, Pi, Gemini CLI). Terminal multiplexers such as Herdr attribute usage to each underlying harness without double-counting._
<!-- STATS-END -->

<!-- PROJECTS-START -->
## Projects

- **[task-manager-python](https://github.com/alex-solovyev/task-manager-python)** -- No description
<!-- PROJECTS-END -->

<!-- CONTRIBUTIONS-START -->
## Contributions

- **[aidevops](https://github.com/marcusquinn/aidevops)** -- Vibe-Coding is easy. DevOps is hard. AI DevOps automates your software, business, and personal development with managed infrastructure through AI chat in OpenCode. Opinionated tools, services, CLI & API tech-stack — for speed, security, and 24/7 results. Open-source-preferred, and SOTA everything.
- **[jquery-ui](https://github.com/jquery/jquery-ui)** -- The official jQuery user interface library.
- **[openwrt-slide-switch](https://github.com/jefferyto/openwrt-slide-switch)** -- Translate slide switch position changes into normal button presses
- **[quickfile-mcp](https://github.com/marcusquinn/quickfile-mcp)** -- MCP server for QuickFile UK accounting software - invoices, clients, purchases, banking, and reports
- **[ru-study-python](https://github.com/dualboot-partners/eu-python-learn-challenge)** -- No description
- **[shadowsocks](https://github.com/shadowsocks/shadowsocks)** -- No description
- **[tambo](https://github.com/tambo-ai/tambo)** -- Generative UI SDK for React
- **[wordpress-cd](https://github.com/rossigee/wordpress-cd)** -- No description
- **[wordpress-cd-s3](https://github.com/rossigee/wordpress-cd-s3)** -- Wordpress CD driver to deploy WP artifacts to S3 buckets.
- **[yc-remote-dev](https://github.com/MrRTi/yc-remote-dev)** -- Terraform config for remote dev environment at Yandex Cloud
<!-- CONTRIBUTIONS-END -->

## Connect

[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/alex-solovyev)
---

<!-- UPDATED-START -->
_Stats auto-updated 2026-12-15 18:00 UTC by [aidevops](https://aidevops.sh) pulse._
<!-- UPDATED-END -->

<!-- TOTAL-CONTRIBUTIONS-START -->
<div align="center">
  <a href="https://commit-history.com/alex-solovyev?metric=total" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/contributions/total-dark.svg" />
      <img alt="alex-solovyev's cumulative total GitHub contributions" src="assets/contributions/total-light.svg" width="960" />
    </picture>
  </a>
</div>

[Verify on commit-history.com](https://commit-history.com/alex-solovyev?metric=total) · [Chart data](assets/contributions/total.json)

Includes commits, issues, pull requests, reviews, repositories, and restricted contributions. Refreshed daily through the prior UTC day; commit-history.com may use a different refresh cutoff. GitHub controls link navigation—Ctrl/Cmd-click opens verification in a new tab.
<!-- TOTAL-CONTRIBUTIONS-END -->
