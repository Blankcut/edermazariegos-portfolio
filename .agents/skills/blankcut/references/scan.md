<!-- Managed by Blank Cut: written by `blankcut init` and refreshed by `blankcut sync`. Edits to this file are overwritten. -->

# Image vulnerabilities — `blankcut scan`

Every image the platform builds is scanned (Trivy) **before** it is pushed, and the images that are
running are re-scanned on a schedule. Only findings **with a published fix** are reported, so every
one of them is actionable.

```bash
blankcut scan            # JSON when piped -- every finding, its package, installed and fixed version
blankcut scan --app <APP>
```

## When a build was blocked

The CI run fails with "image scan blocked the push". The image was built and not pushed, so the app
keeps running its last good build and nothing is down. Retrying the run changes nothing: the same
code gives the same findings.

1. `blankcut scan --app <APP>` — the **last build** view is the blocked build. Each finding names the
   package, the version installed, the version that fixes it, and where in the image it was found
   (`target` for the lockfile or OS, `paths` for each installed copy).
2. Fix each one in the repository, as below, and run the tests.
3. Push. The new build is scanned; if it is clean it is pushed and deploys as usual.
4. Only for a finding that cannot be fixed yet, request a waiver (further down). The build stays
   blocked until the Blank Cut team approves it, so tell the person you are working with that you
   asked and why. Once `blankcut scan waivers` shows it approved, re-run the failed workflow run.

Never get around the scan: no skipped or edited scan step, no build pushed another way, no image
from another registry, no downgrade to make a finding disappear from the report.

## Fixing a finding

1. **OS packages** (`"class": "os-pkgs"`) — move the Dockerfile's `FROM` to a newer patch of the same
   base image, or upgrade the package in the Dockerfile (`apk upgrade --no-cache <pkg>` /
   `apt-get install --only-upgrade <pkg>`). One base-image move usually clears most of them.
   If a rebuild leaves an Alpine finding whose `fixed` version is already published, the build
   cache reused the upgrade step: a `RUN` whose text has not changed is not run again. The
   platform's Dockerfile has `ADD https://dl-cdn.alpinelinux.org/alpine/latest-stable/main/aarch64/APKINDEX.tar.gz /tmp/apkindex.tar.gz`
   on the line before its `apk upgrade`, which makes that step re-run whenever Alpine publishes.
   Add it if yours lacks it, and keep it.
2. **App dependencies** (`"class": "lang-pkgs"`) — bump the package to the `fixed` version in the
   lockfile named by `target` (`npm install <pkg>@<fixed>`, `go get <module>@<fixed>`,
   `pip install '<pkg>>=<fixed>'`), then run the tests. Prefer the smallest bump that reaches the
   fixed version.
   - **A package your app does not list itself** (it comes in through another dependency) is not
     fixed by installing it by name, which only adds a second copy. `npm update <pkg>` moves it as
     far as the packages that need it allow. If that stops short of the fixed version, upgrade the
     package that brings it in, or pin it with `overrides` in `package.json` (`resolutions` for
     Yarn and pnpm), and check the lockfile holds no copy below the fixed version.
   - **A package inside a tool the image carries** is not your app's dependency, and no change to
     `package.json` clears it. The finding's `paths` say where it is: under
     `usr/local/lib/node_modules/npm/` it belongs to the npm that ships in the Node base image.
     If nothing runs npm when the app is serving, remove it in the final stage of the Dockerfile
     (`rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx`, as the
     platform's Dockerfile does). If the app needs it, install the newest release of the tool in
     the Dockerfile. If the newest release still carries the vulnerable version, that is a
     finding nobody can fix yet: request a waiver and say so.
3. Push. The next build is scanned again; `blankcut scan` shows the new result.

A finding under **running now** that the last build does not have was published after the image
was built. Nothing in the repository needs to change: run the build again (re-run the newest run of
the build workflow, or push any commit) and the fresh image picks up the fix.

Work most-severe first, and soonest **fix-by date** first. Each open CRITICAL/HIGH finding has one,
three days after the platform first saw it; `blankcut scan` prints it, or `OVERDUE since <date>`.
The **policy** in the output says whether this app's builds are blocked. Under `block`, a build is
built but **not pushed** — the CI run fails with "image scan blocked the push" — when it adds an
unwaived CRITICAL/HIGH finding, or when a finding that was already there is past its fix-by date.
A finding the running app already had does not stop the next build before its date. `running`
findings that are not in the last build are CVEs published since the image was built — a rebuild
picks up their fixes.

## A finding that cannot be fixed yet

If a finding cannot be fixed yet — no release of the package fixes it, or the fixed release breaks
the app and you have tried — do not work around the scan. Request a **waiver** for that one finding,
with the reason, and tell the user you did:

```bash
blankcut scan waive --vuln <id> --pkg <pkg> --reason "<why it cannot be fixed yet>"
blankcut scan waivers          # this app's waivers and their status
```

`--vuln` and `--pkg` are the finding's `id` and `pkg` exactly as `blankcut scan --json` reports
them. A request changes nothing until the Blank Cut team approves it (they are notified); approvals
usually expire, so the finding comes back for review. An approval applies from the next build: it
does not push a build that was already blocked, so run that build again. If the finding still
cannot be fixed when its waiver is about to lapse, request it again in its last 14 days, saying why;
the approval stays in force while the renewal is reviewed. Rules:

- **Fix first.** A waiver is for what cannot be fixed, not for what is inconvenient. "The build is
  blocked" is not a reason — upgrading the package is the fix.
- **One finding per request, and only real ones.** The request is refused unless the finding is in
  the app's current scan; never request one per finding to clear a report.
- **Say what you tried.** The reason is what the reviewer decides on: name the release you need and
  why it is unavailable, or what broke when you upgraded.

Help from the Blank Cut team (billed as support time) is requested from the app's Security panel in
Meerkat.
