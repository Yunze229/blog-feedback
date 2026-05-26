# Yunze Blog — Feedback / 反馈

Public issue tracker for [duyunze.com](https://duyunze.com). Open an issue for:

- **Bugs** — page broken, link 404, form failing, image missing
- **Typos / 错别字** — spelling, grammar, translation mismatch
- **Feature ideas** — something the blog could do but doesn't

For **comments on a specific post**, use the comment box at the bottom of that post (powered by giscus). This issue tracker is for cross-cutting feedback, not per-post discussion.

For **anything else** (or if you don't have a GitHub account), email mom directly: **hxz49@hotmail.com**.

---

## How issues are handled

1. You open an issue using one of the templates.
2. A Claude triage bot adds priority + language labels and posts a short summary comment.
3. Mom and Yunze look at it. If it needs a code change, the actual fix lands in the [main blog repo](https://github.com/Yunze229/yunze229.github.io); the corresponding issue here gets closed with a link.

Personal data (full names, addresses, anything you wouldn't say in a public letter) doesn't belong here — it's a **public** repo.

---

## Why a separate repo?

The blog source is `Yunze229/yunze229.github.io`. Keeping issues here means:

- Outside contributors don't need write access to anything.
- The Claude triage bot's permissions stay narrow (only this repo).
- The main repo's commit history stays focused on code, not back-and-forth feedback.

Borrowed from [xiaolai/lixiaolai-com-issues](https://github.com/xiaolai/lixiaolai-com-issues), which uses the same split.
