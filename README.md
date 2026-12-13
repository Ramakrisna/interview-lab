# Interview Lab

A self-contained study site for backend interviews. It has three parts:

- **Infra units:** the building blocks of a system design answer, explained and run by hand: kernel basics (namespaces, cgroups, page cache), Docker, Kubernetes, load balancers, Redis, Kafka, CDNs, SQL vs NoSQL and Elasticsearch.
- **Coding and design practice** (`practice.html`): 7 coding problems and 2 architecture problems, with an in-browser Python editor.
- **Working with AI:** short, practical lessons on LLM APIs, agents and AI coding tools.

**Live site:** https://ramakrisna.github.io/interview-lab/

## What's in it

**Infra units.** Each unit has the same five parts:

1. What the tool is, in one spoken-style answer with an analogy.
2. The concepts it relies on, defined first.
3. How it works, with diagrams.
4. A hands-on lab with copyable commands and expected output (Docker is the only requirement).
5. What to say in an interview: a pitch, the trade-offs and likely follow-ups.

**Coding practice.** The problems are Top K frequent, longest substring, merge intervals, course schedule, LRU cache, coin change, and merging contact records from two sources (union-find plus conflict rules). Each problem has:

- a timer and hints that unlock one at a time;
- a hidden solution with pitfalls and senior follow-ups;
- a Python editor that runs real tests in the browser;
- an **Efficiency** check, where you write your Big-O claim and *Measure my code* times your solution on growing inputs to test it.

**Design practice.** A rate limiter for a payments API, and webhook delivery. Both have full model answers.

## How it works

- Plain HTML, CSS and JavaScript, with no build step and no backend.
- Python runs in the browser with [Pyodide](https://pyodide.org) 0.26.4, inside a Web Worker. The worker has a trace-based 10-second guard, so an infinite loop can't freeze the page.
- Pyodide is self-hosted in `py/`. The site was first built for a host that blocked the CDN's `.zip` download, so the standard library is shipped base64-encoded in `py/stdlib.js` and served through a patched `fetch`.
- Progress (labs done, problems solved, your code) is kept in your browser's `localStorage`.

Run it locally with any static server:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## How it was built

I designed and directed this with Claude Code as an agentic coding workflow. I set the scope, the structure of each unit and the exercises, and reviewed and tested every change. That included fixing real issues found while running the labs, such as cgroup v1 vs v2 paths. Most of the code was written by the AI. The "Ask Claude" exercise runners only work when the page is opened inside Claude, and show as unavailable here.

The daily AI lessons in `ai-daily.json` are a snapshot. The live copy is updated by a scheduled task.
