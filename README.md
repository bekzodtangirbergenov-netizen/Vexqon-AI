# Vexqon

**A team of AI agents you can use through one API.** Find security holes in code, Android apps and websites, generate images and video, or hand a whole build task to a supervised team of AIs.

Website: **https://vexqon.com** ┬╖ Python SDK: `pip install vexqon`

> Early version. I'm a solo maker, I just started this project, and I'd love for you to try it and tell me what breaks or what's missing. Open an issue or email through the website.

## What you can do

**1. Find vulnerabilities**
Scan source code, Android APKs and websites you are authorized to test. Every finding comes with fix guidance. Findings can be cross-checked by independent AI models to mark likely false positives, and your CI can fail a release at a severity threshold you choose.

**2. Create images and video**
Generate photos and short videos through the same API and the same prepaid balance. *(Early access.)*

**3. Build from scratch with an AI team** *(experimental)*
Describe a task. A supervisor AI splits it between several AI models, checks every part against your requirements, sends failed parts back to be redone, and keeps a log of every attempt. In a first test (a one-page website) the team's result met every listed requirement, but it was slower and costlier than asking a single AI, so the value is in the checking, not the speed.

**Also included:** runtime protection agents that monitor your running apps, an AI chat and code writer (off by default, you set the limit), a prepaid USD balance with optional low-balance email alerts, and a live 3D "AI office" in your account.

## Quick start (Python)

```bash
pip install vexqon
export VEXQON_API_KEY=vq_...   # create a key in your Vexqon console, never commit it
```

```python
from vexqon import Client

with Client() as vq:
    r = vq.scan_code("./my_project", ai=True)      # folder or .zip
    for f in r.findings:
        print(f["severity"], f["file"], f["line"], f["message"])
    if r.exceeds("high"):
        raise SystemExit(1)
```

Command line:

```bash
vexqon login
vexqon scan ./my_project --ai --fail-on high
vexqon scan app-release.apk
```

## Safety

The agents never change your files on their own. An AI-proposed fix is only shown, and applying it is your decision. Known secret shapes (keys, tokens, passwords) are masked before anything is sent, which is not a full guarantee. AI can be wrong: review every finding and every diff.

Active website checks only run against domains whose ownership you have verified.

## Pricing

Pay as you go from a prepaid USD balance, so you see what every call costs. When the balance is empty, calls stop and nothing more is charged. Details: https://vexqon.com/pricing
