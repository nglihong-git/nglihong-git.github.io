# Nightly VCS Delta Commit

General rule: user and Muse are an MCP relationship. Everything organized, knowledge recorded, keep improving, never repeat same mistakes, never waste each other's time or resources.

## Purpose
Every night, if the day produced new findings or delta changes in any of our repos, create a new VCS commit capturing exactly that delta. No empty commits. No silent loss of uncommitted learning.

## Repos in scope
- Master skills repo: `~/workspace/custom-skills/` (all custom skills, per-skill tags `<skill>/vX.Y.Z`)
- Any other workspace repo with `.git` that changed that day: discover with `find ~/workspace -maxdepth 3 -name .git -type d`, skip node_modules, caches, browser profiles, vendored checkouts not ours.

## Nightly run, about 23:15 ET
1. For each repo: `git status --short`, `git diff --stat`, untracked files list.
2. No changes: log no-delta in state file, no commit, no chat message unless user asked that night.
3. Changes present:
   - Review diff for secrets first: keys, tokens, passwords, codes, auth URLs, personal identifiers. Never commit secrets. If found, exclude that file/hunk, report plainly, leave file untracked and gitignored if appropriate.
   - Group delta by skill/project. Update that skill CHANGELOG.md with dated entry: finding, failure trap, faster route, what changed.
   - Bump semver when skill behavior/knowledge materially changed: patch fix/trap, minor new workflow/capability, major breaking restructure. Annotated tag `<skill>/vX.Y.Z`.
   - Update master README version index when versions change.
   - Commit message: `<skill> vX.Y.Z: <finding in one line>`, body lists delta files and evidence. One commit per skill/project when deltas are separable, one combined commit only when truly coupled.
4. Verify: `git status` clean or only intentional exclusions remain, `git log -1 --stat`, tags listed. Record commit hashes in state file.
5. Report in main chat only when commit created or secret/blocker found: repo, commit hash short, skills changed, version bumps, delta summary. Silent when no delta.

## Failure traps
- Untracked new skill folder is delta, commit it whole after secret scan, initial version v1.0.0 tag.
- Generated artifacts, caches, logs, screenshots, backups: gitignore, never commit bulk.
- Submodule/nested git inside master repo: preserve history, subtree merge or remove nested .git only with history preserved, never flatten silently.
- Commit before publishing/sharing anywhere, push mirrors exact tagged revision.
- Never amend or rewrite published tags. Fix forward with new patch version.

## State
`~/workspace/goals/nightly-vcs-delta-commit/hidden_files/state.json`: last run date, repos checked, commits created hashes, no-delta nights.
Build log same folder BUILD_LOG.md, dated entries, verification result.

## <owner>.github.io front door refresh (user correction, 2026-12-30)
The repo needing refresh is <owner>/<owner>.github.io. Specifically its README.md and front page index.html, the web host front door. Every nightly run, and whenever delta changes land that day, refresh README.md + index.html to reflect current tools, project sites, skills library, versions, latest commits. Tesla key path, callback.html, .nojekyll untouched, verified HTTP 200 byte identical after push. One place only, no mirrors: GitHub io repo canonical for public front door and shareable SKILL.md links, local repos working copies delta synced.
