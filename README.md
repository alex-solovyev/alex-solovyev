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
| Interactive human attention | 2.0h | 13.2h | 32.6h | 114.2h |
| Interactive AI generation | 1.1h | 42.7h | 108.7h | 381.7h |
| Worker-classified human attention | 0.0h | 8.2h | 83.8h | 161.0h |
| Worker/headless AI generation | 0.0h | 263.4h | 1706.9h | 2345.2h |
| Additive observed work | 3.1h | 327.0h | 1,928.7h | 2,993.7h |
| Interactive sessions | 5 | 58 | 470 | 905 |
| Worker sessions | 34 | 1,372 | 7,600 | 12,696 |

_Input activity from linux-input-activity; collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 66 days of local assistant session history (not extrapolated)._

_Assistant session sources: Antigravity CLI (agy), Claude Code, OpenCode, OpenCode 2._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 311,240 | 642K | 94.6M | 41,727.5M | 1,390.5M | 96.8% | 7,410 | 1,785.5h |
| claude-opus-5-5 | 13,055 | 26K | 4.4M | 1,850.5M | 49.1M | 97.4% | 200 | 68.9h |
| claude-opus-5 | 5,294 | 10K | 2.3M | 683.0M | 30.7M | 95.7% | 331 | 45.5h |
| claude-haiku-5-5 | 2,025 | 8K | 7.4M | 13.2M | 95.0M | 12.2% | 1,846 | 27.1h |
| gemini-4-neon | 532 | 7.8M | 591K | 117.2M | 0 | 93.7% | 10 | 2.3h |
| claude-fable-5-2 | 2 | 8 | 3K | 0 | 47K | 0.0% | 2 | 0.1h |
| **Total** | **332,148** | **8.5M** | **109.4M** | **44,391.7M** | **1,565.5M** | **96.6%** | **8,645** | **1,929.4h** |

_46,075.2M total tokens processed. 96.6% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 341,893 | 705K | 104.4M | 45,721.0M | 1,526.8M | 96.8% | 8,165 | 1,880.7h |
| gpt-6.1-sol | 141,165 | 377.2M | 28.5M | 14,038.3M | 0 | 97.4% | 3,284 | 522.3h |
| claude-opus-5-5 | 18,170 | 37K | 6.1M | 2,492.9M | 65.2M | 97.4% | 310 | 85.2h |
| gpt-6-astra | 17,686 | 25.6M | 2.7M | 2,441.4M | 0 | 99.0% | 19 | 102.5h |
| claude-opus-5 | 6,724 | 13K | 2.8M | 869.5M | 39.0M | 95.7% | 340 | 69.9h |
| gpt-6-luna | 2,745 | 47.3M | 2.0M | 162.5M | 0 | 77.5% | 563 | 7.3h |
| claude-haiku-5-5 | 2,301 | 9K | 8.3M | 14.7M | 107.2M | 12.1% | 2,099 | 30.4h |
| gemini-4-neon | 532 | 7.8M | 591K | 117.2M | 0 | 93.7% | 10 | 2.3h |
| gpt-6-sol | 389 | 512K | 46K | 55.8M | 0 | 99.1% | 1 | 2.4h |
| claude-sonnet-5 | 30 | 58 | 6K | 1.9M | 170K | 92.0% | 2 | 0.1h |
| claude-fable-5 | 21 | 42 | 4K | 1.1M | 66K | 94.5% | 1 | 0.1h |
| claude-fable-5-2 | 2 | 8 | 3K | 0 | 47K | 0.0% | 2 | 0.1h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **531,659** | **459.3M** | **155.8M** | **65,916.8M** | **1,738.6M** | **96.8%** | **13,366** | **2,703.4h** |

_68,270.7M total tokens processed. 96.8% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 331,590 | 45,948.1M | 531,101 | 68,143.5M | 13,353 |
| Antigravity CLI (agy) | 532 | 125.7M | 532 | 125.7M | 10 |
| Claude Code | 25 | 1.3M | 25 | 1.3M | 2 |
| OpenCode 2 | 1 | 0 | 1 | 0 | 1 |
| **Total** | **332,148** | **46,075.2M** | **531,659** | **68,270.7M** | **13,366** |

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
_Stats auto-updated 2026-12-12 14:01 UTC by [aidevops](https://aidevops.sh) pulse._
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
