---
name: betterleaks-cloud
description: "Use when the user wants to scan GitHub repos and S3, R2 or MinIO buckets for leaked secrets. Runs the Betterleaks Cloud - GitHub & S3 Secret Scanner Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Betterleaks Cloud - GitHub & S3 Secret Scanner

Find leaked API keys and wallet keys in GitHub orgs, repos, PRs, gists and S3 buckets with Betterleaks, the Gitleaks successor. Optional live checks.

Follow this plan. It is the README prompt, in the user's words:

> Scan GitHub repos and S3, R2 or MinIO buckets for leaked secrets with Betterleaks Cloud (anshumanatrey/betterleaks-cloud).
> 1. Ask me for the target (a repo, an organization, a search or a bucket), and confirm it is mine or one I may scan.
> 2. Run ONE scan. No test runs, no repeats.
> 3. Fetch every finding the run returns, not just the first page, and show them all: secret type, where it was found, and whether it is live, most severe first.

## Using the tool

- The `betterleaks-cloud` MCP server (`https://mcp.apify.com?tools=anshumanatrey/betterleaks-cloud`) runs the Apify actor `anshumanatrey/betterleaks-cloud`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- No Apify account yet: https://apify.com/anshumanatrey/betterleaks-cloud?fpr=free-access (Try for free: $5 of free usage every month, no card).
