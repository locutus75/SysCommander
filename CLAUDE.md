# SysCommander

General way of working: follow the owner's project guideline (in Dutch, in a private repository, so the link only opens for the owner)
https://github.com/locutus75/AI-Projects-Manager/blob/main/PROJECTRICHTLIJN.md
(branches, pull requests, user interface, going live, secrets). Anything in this file takes precedence over it.

Hard rules, even if the guideline cannot be opened:
- Never push directly to main; always use a branch and a pull request.
- Do not merge or deploy anything without explicit approval from locutus75.
- Never commit secrets; only .env.example with empty values.
- No native browser popups (`alert()`, `confirm()`, `prompt()`); use a dialog in the style of the app.

## Project
- Purpose: browser platform game about the history of Syscoin, with an optional on-chain leaderboard.
- Stack: plain JavaScript without a build step or dependencies (`index.html`, `js/`); the leaderboard has its own [README](leaderboard/README.md).

## Running and testing locally
- Run: open `index.html` in a browser
- Test: `node tools/check-levels.js`, `node tools/test-replay.js` and `node tools/test-names.js`
- Keep gameplay deterministic: no `Math.random`, `Math.sin`, `Math.cos` or `Math.atan2` in game code. See "Verifiable runs" in [README.md](README.md).

## Going live
- Type: GitHub Pages on https://syscommander.org. **A merge to main goes live** within a few minutes. Approval to merge is also approval to deploy; say so in the pull request.
- The leaderboard (contract and referee Worker) is deployed separately and by hand, only by locutus75.
- Rollback: revert the merge through a pull request.
