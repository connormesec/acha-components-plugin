# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

ACHA Components is an older WordPress plugin for ACHA team sites (schedule, roster, game summaries, Facebook-to-post import, upcoming games and ticketing). The last change was in October 2024, and Puck Press now covers most of the same ground. Ask Connor whether any live site still uses it before changing anything here.

README.txt is still the WordPress plugin template and doesn't describe this plugin.

## Where the parts live

The plugin calls AWS API Gateway (`acha-componenets-game-summary-api`, us-east-2) for game summaries and Facebook post import, from `public/class-acha-components-public.php`. Those Lambda functions' source is not in this repo.

Note the repo has both `main` and `master` branches. `main` is the default.

## Ownership and where this runs

- **Owner:** Connor Mesec. This repo on GitHub is the single source of truth. Work from a clone of `connormesec/acha-components-plugin`, not from a copy on one computer.
- **System map:** SYSTEMS.md (kept privately, not in this public repo) says which repo or AWS service owns each part of the hockey sites. Check it before changing code that talks to another service.
- **Live sites:** all client sites run on one Hostinger hosting account. See the Sites tab of the Website Clients sheet for the list.
- **Approval rule:** never change a live website, publish a release, push a tag or merge to `main` without Connor's yes. Open a pull request instead.
- **Secrets:** this repo is public. Never commit keys, passwords, tokens or `.env` files. API keys live in WordPress options on each site or in AWS, never in code.
