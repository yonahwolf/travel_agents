# Travel Agents — Claude Code Subagent System

A set of four specialized [Claude Code](https://claude.ai/claude-code) subagents for vacation planning. The agents share a single profile file containing your loyalty program numbers, points balances, and credit card travel benefits — so every search is personalized to your actual situation.

## What's Included

| File | Agent Name | What It Does |
|------|-----------|--------------|
| `travel-profile.md` | *(data file)* | Stores your loyalty numbers, points balances, and CC benefits |
| `travel-profile-manager.md` | `travel-profile-manager` | Detects profile gaps and walks you through filling them in |
| `flight-searcher.md` | `flight-searcher` | Compares cash fares vs miles redemptions vs credit card point transfers |
| `lodging-searcher.md` | `lodging-searcher` | Compares hotels (with loyalty perks) against Airbnb/VRBO based on group size |
| `car-rental-searcher.md` | `car-rental-searcher` | Finds the best rental rate and tells you exactly what insurance to decline at the counter |

## Setup

1. Copy the agent files into `~/.claude/agents/`:

```bash
cp travel-profile-manager.md flight-searcher.md lodging-searcher.md car-rental-searcher.md ~/.claude/agents/
```

2. Copy the profile template to `~/.claude/`:

```bash
cp travel-profile.md ~/.claude/travel-profile.md
```

3. In Claude Code, run the profile manager to fill in your loyalty info:

```
Check my travel profile for gaps
```

The agent will walk you through your airline programs, hotel programs, rental car memberships, and credit card benefits — tier by tier (Critical → Recommended → Optional).

## How to Use

Once your profile is set up, just ask naturally:

| What you say | Agent that activates |
|---|---|
| `"Check my travel profile for gaps"` | `travel-profile-manager` |
| `"Find flights from ORD to Tokyo in April for 2"` | `flight-searcher` |
| `"Find lodging in Miami, 4 adults, 5 nights, $200/night budget"` | `lodging-searcher` |
| `"Search for a rental car in Maui for 7 days"` | `car-rental-searcher` |

## What Each Agent Actually Does

### `travel-profile-manager`
Reads your profile and classifies missing fields into three tiers:
- **Critical** — blocks search agents from functioning (e.g., no home airport set)
- **Recommended** — reduces search quality (e.g., miles balance is 0, can't calculate redemption value)
- **Optional** — nice to have (e.g., TSA PreCheck number, Costco membership)

Fills in gaps interactively, one field at a time, and writes updates back to the profile file.

### `flight-searcher`
- Searches cash prices across Google Flights, Kayak, and Expedia
- Looks up saver award availability on your preferred airlines
- Calculates credit card transfer partner opportunities (e.g., Chase UR → United at 1:1)
- Factors in remaining annual travel credits (e.g., the CSR's $300 credit)
- Outputs a comparison table of all viable options and states a single best-value recommendation

### `lodging-searcher`
- Applies **group size logic**: 1–2 travelers favor hotels; 3–4 compare 1 vacation rental vs 2 hotel rooms; 5+ travelers usually favor a vacation rental
- Searches preferred hotel chains with loyalty redemption math (cents-per-point vs benchmark)
- Applies your elite status benefits: free breakfast, suite upgrades, late checkout
- Searches Airbnb and VRBO using **total price including cleaning fees** (not the misleading nightly rate)
- Outputs a unified comparison table with per-person cost and loyalty value

### `car-rental-searcher`
- **Analyzes your credit card CDW coverage first** — if you have primary CDW, you should decline the rental company's insurance and save $15–40/day
- Matches your loyalty status to concrete benefits (National Executive Aisle, Hertz President's Circle, etc.)
- Searches direct company sites plus Kayak, Costco Travel, and AutoSlash
- Outputs a comparison table with net cost after insurance savings
- Provides counter pickup tips so you know exactly what to say and do

## Profile Structure

`travel-profile.md` uses YAML frontmatter for machine-readable data and a markdown body for your own notes. Key sections:

- **Airlines** — program, account number, status level, miles balance, preferred flag
- **Hotels** — program, account number, status level, points balance, preferred flag
- **Rental Cars** — program, account number, status level, preferred flag
- **Credit Cards** — travel credit, lounge access, transfer partners (airlines + hotels), CDW insurance type, trip delay/cancellation coverage
- **Preferences** — home airport, cabin class, hotel tier, max layovers, group size default, TSA PreCheck KTN
- **Profile Gaps** — boolean flags agents use to quickly detect unconfigured sections

All sensitive fields are marked `# FILL IN` and stored only on your local machine.

## Model Choices

| Agent | Model | Reason |
|---|---|---|
| `travel-profile-manager` | sonnet | Reasoning about program values and benefits |
| `flight-searcher` | sonnet | Points math, transfer partner logic, multi-option trade-offs |
| `lodging-searcher` | sonnet | Group size analysis, points CPP calculations |
| `car-rental-searcher` | haiku | Most mechanical task — fast and cost-efficient |
