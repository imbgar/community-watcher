# Community Watcher

A read-only community monitoring tool that helps collectors and enthusiasts stay informed about product drops and restocks by aggregating publicly available information from community discussions.

## What It Does

Community Watcher periodically reads public posts from a small number of hobby-focused subreddits and extracts product release information (dates, vendors, availability) using simple keyword matching. It then presents this information in a consolidated dashboard so users don't have to manually check multiple communities throughout the day.

**This tool exists to help people.** Collectors often miss limited product releases because information is scattered across multiple communities. Community Watcher solves this by bringing everything into one place with clear confidence ratings so users can make informed decisions about where to look.

## How It Works

1. **Read-only polling** - Fetches new posts from a handful of subreddits using Reddit's official OAuth2 API (`GET /r/{subreddit}/new`)
2. **Keyword extraction** - Matches posts against a curated list of product-related keywords (vendor names, product types, release terminology)
3. **Signal aggregation** - Combines multiple mentions of the same product into a single entry with a confidence score
4. **Dashboard display** - Shows aggregated drop information in a simple web UI

## Reddit API Usage

- **Read-only** - The app never posts, comments, votes, messages, or modifies any Reddit content
- **Low frequency** - Approximately 1 API request per subreddit every 5 minutes (~4 requests total per cycle)
- **Respects rate limits** - Implements exponential backoff and stays well within Reddit's 100 requests/minute free tier
- **No scraping** - All data access goes through Reddit's official OAuth2 API endpoints
- **Minimal data retention** - Only stores post metadata relevant to product drops; no user data is collected or stored
- **No user tracking** - We do not track, profile, or store information about Reddit users

## Monitored Subreddits

The app monitors a small, fixed set of hobby collector communities:

- r/PokemonTCGDrops
- r/PKMNTCGDeals
- r/PokemonTCG
- r/PokeInvesting

## Privacy & Data Handling

- No personally identifiable information (PII) is collected
- No Reddit usernames or user profiles are stored
- Only public post titles, timestamps, and body text are processed
- Extracted product information (vendor, date, price) is the only data retained
- Aggregated drop information will be provided free of charge via a dedicated subreddit and Discord server (currently in active development)

## Tech Stack

- **Language:** Go
- **Database:** PostgreSQL (product drop data)
- **Cache:** Redis (deduplication)
- **Deployment:** Kubernetes (Helm chart)
- **Notifications:** Discord webhooks (optional)

## License

MIT
