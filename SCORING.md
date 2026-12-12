# How the score is calculated

This describes the scoring as it stands in `index.html`. All of it runs in the browser; `server.py` calculates no scores. The AI review's 1–10 per section is chosen by Claude and is not part of the 0–100 score.

The calculation has three layers: each **check** earns a fraction of its points, each **category** is the share of its points earned, and the **overall** score is a weighted sum of the categories, with weights set by the goals you pick.

## 1. Checks

Every category is a list of checks: `{ label, pts, got, ev, advice }`. `pts` is what the check is worth; `got` is how far you meet it, from 0 to 1. `got` is set in one of five ways:

| Kind | Formula | Used for |
|---|---|---|
| Yes/no | `1` or `0` | Profile README, photo, Featured section, checklist items |
| Linear up to a target | `min(1, x / target)` | Active days ÷ 30, external PRs ÷ 5, posts ÷ 12, About length ÷ 200 |
| Log scale | `min(1, log10(x + 1) / log10(full + 1))` (`logScale`) | Followers (full at 500), stars (1,000), Stack Overflow reputation (5,000) |
| Steps | fixed values by range | Writing recency, LinkedIn post recency, headline quality |
| Share that agree | biggest matching group ÷ profiles compared (`matchCheck`) | Same handle, name or photo across platforms |

The log scale rewards early progress most: 10 stars gives about 0.35 and 100 stars about 0.67.

## 2. Categories

```
category score = round( Σ(pts × got) / Σ(pts) × 100 )
```

This is `sum()` in `index.html`. Points per check:

### Open source — `scoreOSS` (GitHub API)

| Check | Points | `got` |
|---|---|---|
| Profile fields (name, bio, link, location or company) | 12 | fields filled ÷ 4 |
| Profile README | 10 | yes/no |
| Followers | 10 | log scale, full at 500 |
| Stars on original (non-fork) repos | 18 | log scale, full at 1,000 |
| Repos have descriptions | 10 | share described; scaled down if fewer than 3 repos |
| Active days in the last 90 | 22 | `min(1, days / 30)` |
| PRs opened to others' repos, last 90 days | 18 | `min(1, PRs / 5)` |

With no GitHub username the category is a single 100-point check with `got: 0`, so it scores 0.

### Writing — `scoreWriting` (dev.to, Medium, Substack)

| Check | Points | `got` |
|---|---|---|
| Posts in the last 12 months (all three combined) | 65 | `min(1, posts / 12)` |
| Recency of the newest post | 35 | under 30 days = 1, under 90 = 0.6, under 365 = 0.2, else 0 |

Medium's feed returns only the latest 10 posts, so a Medium-only writer counts as at most 10 posts.

### Professional (LinkedIn) — `scoreLinkedIn` (browser extension import)

| Check | Points | `got` |
|---|---|---|
| Profile photo | 8 | yes/no |
| Headline names a specialty, not just a title | 14 | 1 if 40+ characters and not a bare "Title at Company"; 0.3 if any headline; else 0 |
| About section | 14 | `min(1, characters / 200)` |
| Experience bullets include numbers | 16 | `min(1, numbers found / 3)` |
| Skills listed | 8 | yes/no |
| Featured section | 10 | yes/no |
| 3+ recommendations received | 10 | `min(1, recs / 3)`; 0 if unknown |
| Posted in the last 30 days | 12 | 30 days or less = 1, 90 or less = 0.4, else 0 |
| Custom profile URL | 8 | 1 unless the URL ends in LinkedIn's random suffix |

With no import the category is a single 100-point check with `got: 0`.

### Community — `scoreCommunity` (Stack Exchange API + checklist)

| Check | Points | `got` |
|---|---|---|
| Stack Overflow reputation | 40 | log scale, full at 5,000 |
| Gave a talk, podcast or workshop in the last 2 years | 25 | checkbox |
| Active in a meetup, Discord or OSS community | 20 | checkbox (ticked by default) |
| Mentor others | 15 | checkbox |

### Consistency — `scoreConsistency` + `scoreIdentity`

| Check | Points | `got` |
|---|---|---|
| GitHub links to your site or LinkedIn | 15 | yes/no |
| Social handle on GitHub | 10 | yes/no |
| Personal website or portfolio | 25 | yes/no |
| Same handle across platforms | 15 | share in the biggest matching group |
| Same name across platforms | 15 | share in the biggest matching group (first + last name) |
| Same photo across platforms | 20 | share in the biggest matching group (photo hashes within 10 of 64 bits) |

The three "same …" checks are left out when fewer than two profiles have that field, so the category total can be 50, 65, 80 or 100 points.

## 3. Overall score

```
overall = round( Σ category score × weight )
```

Weights come from `WEIGHTS`, one row per goal. Each row sums to 1.

| Goal | Open source | Writing | Professional | Community | Consistency |
|---|---|---|---|---|---|
| New role (`job`) | .25 | .15 | .35 | .10 | .15 |
| Open source credibility (`oss`) | .45 | .10 | .15 | .20 | .10 |
| Thought leadership (`thought`) | .15 | .35 | .20 | .20 | .10 |

With several goals selected, `blendedWeights()` averages their rows, so the weights still sum to 1.

The verdict comes from fixed cut-offs: 75+ "Strong signal", 50+ "Solid, with gaps", 30+ "Hard to find", below 30 "Mostly invisible". Colours: 70+ good, 40+ warning, below 40 bad.

## 4. "What to do next"

Every check with `got < 0.95` becomes a recommendation, ranked by the overall points it would add if fully met:

```
gain = (1 − got) × pts / category total pts × 100 × weight
```

The top 8 are shown.

**Example** (`job` goal): with no external PRs, the check is 18 of Open source's 100 points. Meeting it adds 18 to Open source, which is 18 × 0.25 = 4.5 overall points. A missing LinkedIn photo is only 8/100 of Professional, but Professional's weight is 0.35, so it adds 2.8.

## Known quirks

- **A missing source scores 0, not "skipped".** Leaving out GitHub or LinkedIn pulls the overall score down by that category's full weight.
- **Consistency's total depends on how many profiles you link**, because the "same …" checks only appear with two or more profiles. Linking a second, matching profile can change the score in either direction.
- **Community is mostly self-reported**: 60 of its 100 points are checkboxes, and one is ticked by default.
- **Medium is capped at 10 posts** by its feed.
- **The points, targets and weights are hand-picked** and haven't been checked against real outcomes yet. See "Future scope" in the README.
