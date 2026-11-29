# Docs MCP server spike findings

**Run by:** Jason · **Date:**  · **Machine/OS:**  · **docs-mcp-server:** 3.5.0 (Docker)

## §1 Setup (Step 1)
- Time from `docker compose up` to a working web UI: 100 secs
- Telemetry shows as disabled in Settings? Yes
- Problems: None started clean and logged in correct

## §2 `llms.txt` census (Step 2)
```
WolverineFx        https://wolverinefx.io              llms.txt=YES  llms-full.txt=YES
Marten             https://martendb.io                 llms.txt=YES  llms-full.txt=YES
MudBlazor          https://mudblazor.com               llms.txt=no(404)  llms-full.txt=no(404)
Hangfire           https://docs.hangfire.io            llms.txt=no(404)  llms-full.txt=no(404)
FluentValidation   https://docs.fluentvalidation.net   llms.txt=no(404)  llms-full.txt=no(404)
Serilog            https://serilog.net                 llms.txt=no(404)  llms-full.txt=no(404)
xUnit              https://xunit.net                   llms.txt=no(404)  llms-full.txt=no(404)
Shouldly           https://docs.shouldly.org           llms.txt=YES  llms-full.txt=YES
NSubstitute        https://nsubstitute.github.io       llms.txt=no(404)  llms-full.txt=no(404)
WireMock.Net       https://wiremock.org                llms.txt=YES  llms-full.txt=YES
RestSharp          https://restsharp.dev               llms.txt=no(404)  llms-full.txt=no(404)
Newtonsoft.Json    https://www.newtonsoft.com/json     llms.txt=no(404)  llms-full.txt=no(404)
WiX Toolset        https://wixtoolset.org              llms.txt=no(404)  llms-full.txt=no(404)
Microsoft Learn    https://learn.microsoft.com         llms.txt=no(404)  llms-full.txt=no(404)
```
Corrected URLs or notes:

## §3 WolverineFx indexing (Step 3)
| Variant | Time | Chunks | Unique URLs | Notes |
|---|---|---|---|---|
| A: `llms-full.txt` single file | |2227 | 1 | |
| B: website crawl (`llms.txt` per page) | |3030 | 286 | |
| C: GitHub docs at our version tag (optional) | | | | Failed to exexute possibly cos I didn't set up a GH token Repository "JasperFx/wolverine" not found or not accessible |

## §4 Answer quality (Step 4)
**Scale used in this run: 1 = best (the answer is at the top), 5 = worst.** (The template originally said 5 = good; Jason scored 1 = good, and that is how these scores read.) Citations: are the URLs real pages? Noise: does "snippet source" text appear?

| # | Question | A score | B score | C score | Citations OK? | Noise? | Notes |
|---|---|---|---|---|---|---|---|
| 1 | Register an ancillary Polecat store | | | | | | Not sure I understood well enough to assess |
| 2 | Handler discovery and extra assemblies |2 | 2| | | | Indentical A and B results|
| 3 | Transactional outbox with EF Core and SQL Server | 1 | 1 | | | | |
| 4 | FluentValidation with Wolverine HTTP | 1 | 1 | | | |  Indentical A and B results |
| 5 | Schedule a message for later | 4 | 2 | | | | |
| 6 | Running in MediatR Mode | 1 | 1 | | | | |
| 7 | How to handle queries | - | - | | | | |

**Best WolverineFx variant:**

## §5 Other sources (Step 5)
| Library | Pages indexed | Time | Quality 1–5 | Notes |
|---|---|---|---|---|
| MudBlazor | 1 | | | Index it ourselves, or run its MCP in parallel? Mud blazor searchs return nothing. |
| Hangfire | 87 | | 2 | |
| FluentValidation | 60 | 2 | | |
| Private repo: | | | | |

## §6 Real work in Claude Code (Step 6)

Not executing due to local AI policy but lets assume that will work for now ... so have not gone past this point

| Task | Tools called | Did the docs improve the result? | Any APIs not in 6.32.0? | Notes |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## §7 Security and operations (Step 7)
- Read-only mode removed the scrape and job tools? (yes/no)
- Memory (`docker stats`):  · `documents.db` size:
- Refresh time for WolverineFx:

## §8 Verdict (Step 8)
- [ ] **Adopt as-is.** Good enough; move on to the architecture baseline and stories.
- [ ] **Adopt with changes.** List them (e.g. preprocess `llms-full.txt`, add sources, run MudBlazor MCP in parallel):
- [ ] **Rethink.** Why:

Top 3 observations:
1. What did work worked well 
2. Need to address dotnet core bits and mudblazor
3. Need to circle with implementation test 
4. Need to consider security within the tool itself and how the we manage the updated libraries, I assume we are still vulnerable to instruction injection


Open questions for the architecture baseline:

Before moving forward I need to present something to my Infra guys to establish next steps 
