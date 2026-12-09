# NutriHelp API: Security Contributions

Two merged pull requests I made to the NutriHelp backend (Node.js and Supabase) as part of a team project, both reviewed and approved by teammates before merging. This repo holds no code. The code lives in the team repository, and I link to each pull request below.

**Team repo:** [Gopher-Industries/Nutrihelp-api](https://github.com/Gopher-Industries/Nutrihelp-api)
NutriHelp is a nutrition app, and its API handles user accounts and a nutrition chatbot.

## 1. Chatbot security foundation (CS-3)
[Pull request #296](https://github.com/Gopher-Industries/Nutrihelp-api/pull/296), merged September 2026. 7 files changed, 281 lines added.

**Problem:** the chatbot endpoint had no protection against abuse, and nothing recorded what was happening on it.

**What I added:**
- **Rate limiting:** 10 requests per minute per user or IP address.
- **Prompt-injection detection:** a check that flags messages matching known suspicious patterns, such as "ignore all previous instructions".
- **Privacy-safe logging:** the controller logs request metadata, never the message content.
- Both checks are wired into the chatbot's query route.

**How I tested it, end to end with a real logged-in user:**
- After 10 requests, the next ones were blocked with a 429 response.
- A known injection phrase was flagged and a warning was logged.
- A normal nutrition question was not flagged, so the check doesn't get in the way of ordinary use.

## 2. Row-level security on the users table (CS-VULN-008)
[Pull request #308](https://github.com/Gopher-Industries/Nutrihelp-api/pull/308), merged September 2026. 3 files changed, 17 lines added, 10 removed.

**Problem:** row-level security was never turned on for the users table, and the backend treated the public database key as if it were secret. Anyone holding that public key could read the whole users table directly through the database's REST API.

**What I did:**
- Moved every legitimate backend path that reads the users table (login, signup, session and MFA lookups, profile updates) onto the server-side service-role client. This let me turn on row-level security without breaking login, signup or password reset.
- Removed a silent fallback to the public key in the SMS controller. It now fails loudly if the server-side key is missing, so it can't quietly go back to the weaker setup.
- Resolved a merge conflict where another change had moved one session lookup back to the public key, assuming a future policy that didn't exist yet. I kept it on the service-role client and left a comment explaining why.

**How I checked it:**
- Ran the targeted auth tests before and after my change, to confirm the failures already in that suite had nothing to do with it.
- Tested login manually end to end.
- Turned row-level security on with no policies for the public role, then confirmed that a count query using the public key returned 0 rows, where before it returned the whole table.
- Confirmed login still worked with row-level security enforced.

## Skills shown
Node.js (JavaScript), Supabase and Postgres row-level security, API rate limiting, input validation and abuse detection, secrets and key handling, safe logging that avoids personal data, testing a fix before and after, working through pull requests and merge conflicts in a team.

## Limits
- The injection check matches known patterns, so it is a first layer and not a complete defence.
- The chatbot checks were tested against the local server. The separate AI service wasn't running locally, so full end-to-end responses were out of scope for that PR.
- These are two contributions to a shared project, not the whole system.
