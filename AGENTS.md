# Agent instructions

Single entry point for assistants working on **Forgotten Future** book and game prose and lore.

---

## Git and go-live

Catalog repo **`ff-story`** · branch **`main`** · publish origin **`pub1`**.

| Step | Action |
|------|--------|
| 1 | Checkout **`main`**. |
| 2 | **`git push pub1 HEAD:main`** first — server waits for mesh; **push failure = publish failed**. |
| 3 | **`git push gitlab HEAD:main`** after pub1 succeeds. |

Do not add an `atlanta3` remote. That Linode name is retired (`relay-gateway/docs/RELAY_INFRA_OPS.md`). Publish with **`pub1`** and **`gitlab`** only.

---

## What to read for each task

| Task | Document |
|------|----------|
| Consistency playbook (timelines, chapters, lore) | [`docs/AGENT_CONSISTENCY_CHECKLIST.md`](docs/AGENT_CONSISTENCY_CHECKLIST.md) |
| AI ethics | [`docs/AI_ETHICS.md`](docs/AI_ETHICS.md) |
| Story term for a built mind (SI) | [`docs/TERMINOLOGY_SI.md`](docs/TERMINOLOGY_SI.md) |
| YA edition plan | [`docs/PLAN_YOUNG_ADULT.md`](docs/PLAN_YOUNG_ADULT.md) |
| 13+ edition plan | [`docs/PLAN_13_PLUS.md`](docs/PLAN_13_PLUS.md) |
| Chapter index | [`chapters/INDEX.md`](chapters/INDEX.md) |
| Master timeline (source of truth) | [`world-building/timeline/timeline.md`](world-building/timeline/timeline.md) |
| Book and game prose | [Clarity in book and game prose](manuscript/STYLE_GUIDE.md#clarity-in-book-and-game-prose) · [Book viewpoint map](docs/NARRATIVE_STYLE_OPEN.md) |

**Hard rules:** Never rewrite chapter **beats** except grammar/spelling/title when explicitly asked. Never invent calendar systems without updating **`world-building/facts.md`**.

*Last updated: 2026-12-19*
