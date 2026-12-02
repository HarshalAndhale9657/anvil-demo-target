# anvil-demo-target

> ⚠️ **Intentionally vulnerable. Never deploy it or expose it to a network.**
> This repository exists so that
> [A.E.G.I.S.](https://github.com/HarshalAndhale9657/AEGIS) (formerly ANVIL) — an autonomous
> discover → exploit → verify → patch security pipeline — has a safe, known-vulnerable
> target to demonstrate against.

**Try it:** open the live demo at **[anvil-aegis.vercel.app](https://anvil-aegis.vercel.app)**,
connect GitHub, click the demo target and press **Start Scan**. ANVIL clones this repo, finds
the planted bugs, launches the app, exploits it, verifies the exploit deterministically,
writes a fix, re-runs the exploit against the patched app, and opens a pull request.
If you don't have write access here (you won't), it forks the repo into
your account and opens the PR **in your fork**; nothing is sent to this repository.

**Example output:** [#3](https://github.com/HarshalAndhale9657/anvil-demo-target/pull/3), a
fix PR opened by ANVIL with the proof of exploitation and the live re-exploit validation.

## Seeded vulnerabilities

| # | Class | Location | Trigger |
|---|-------|----------|---------|
| 1 | Insecure deserialization (RCE) | `app.py` `/api/v1/user/preferences` | `pickle.loads()` on the `session_prefs` cookie |
| 2 | Path traversal (arbitrary read) | `app.py` `/files/<filename>` | unsanitized `os.path.join` with `..` |

## Run locally

```bash
pip install -r requirements.txt
python app.py            # serves on http://127.0.0.1:9999
```

## What a correct fix looks like

Replace `pickle` with a signed/JSON format for preferences, and canonicalize + confine
the file path (`os.path.realpath` + `os.path.commonpath`) for `/files`. On this target
the scanner's live gate can run, so a patch is accepted only if the patched app still
starts and the original exploit **no longer succeeds** against it.

> Pull requests opened by ANVIL here are left unmerged on purpose, so the demo stays
> exploitable.
