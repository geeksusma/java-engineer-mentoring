# Short-Lived Branches vs Long-Lived Branches

**The longer a branch lives away from `main`, the more it costs to bring it back. Integrate early, integrate often.**

A branch is a promise: *"I will merge this later."* The longer you wait, the more `main` moves, and the bigger the surprise when you finally merge.

> **Goes with:** [Vertical Slicing](../vertical-slicing/vertical-slicing.md) and [Baby Steps](../baby-steps/baby-steps.md). Thin slices and tiny steps are what make short branches possible. If your work is cut thin, your branches can be short.

---

## What "long" and "short" mean

| | Short-lived branch | Long-lived branch |
|---|---|---|
| Lifetime | Hours, at most 1–2 days | Weeks, months, or forever |
| Size of the merge | A few commits, a few files | Hundreds of commits, many files |
| Who else touched the same code meanwhile | Almost nobody | Everybody |
| Merge conflicts | Rare and tiny | Frequent and painful ("merge hell") |
| Code review | 10 minutes, focused | Hours, or "LGTM" without reading |
| Feedback from CI and teammates | Today | When it is too late to change direction |
| Risk when it lands | Low | High: a big bang |

Some branches are long-lived **on purpose**: `main`, `develop`, `release/2.x`. These are *permanent* branches. The problem is **feature work** that lives a long time away from them.

---

## Why long-lived branches hurt

Two developers, same Monday.

```
main ──●──────────────────────────────────────●  (Friday: merge hell)
        \                                    /
Ana      ●───●───●───●───●───●───●───●───●──●     feature/new-checkout (2 weeks)
        \                                    \
Luis     ●───●───●───●───●───●───●───●───●───●    feature/tax-rules (2 weeks)
```

Both rename `OrderCalculator` and change its signature. Nobody notices for two weeks. On Friday:

- 40 conflicting files.
- Tests that passed on each branch fail together.
- Nobody remembers *why* half of the changes were made.
- The release slips.

The cost of a merge does not grow in a straight line with time. It grows **faster**, because every day both sides add changes that the other side does not see.

> *"If it hurts, do it more often."* — Martin Fowler, on Continuous Integration

**Continuous Integration** originally meant exactly this: everyone merges into the mainline **at least once a day**. A team running a "CI server" on 3-week feature branches is not doing Continuous Integration. It is doing Continuous Building.

---

## The four branching flows

The branch length is not chosen in a vacuum. It comes from the **branching strategy** (or *flow*) your team uses. These are the four you will meet in real teams.

### 1. GitFlow

Published by **Vincent Driessen** in 2010 (*"A successful Git branching model"*).

```
main     ──●───────────────────────●──────────●────────     (tags: v1.0, v1.1, v1.1.1)
            \                     / \        /
hotfix/*     \                   /   ●──────●                fix in prod, merge to main + develop
              \                 /            \
release/*      \         ●─────●              \              stabilize, then merge to main + develop
                \       /       \              \
develop    ──●───●─────●─────────●──────────────●──────
              \       /   \             /
feature/*      ●──●──●     ●──●──●──●──●                     branched from develop, merged back
```

**Branches:**

| Branch | Lives | Purpose |
|---|---|---|
| `main` | Forever | Only released code. Every commit is a version tag. |
| `develop` | Forever | Integration branch for the next release. |
| `feature/*` | Days to weeks | One feature, branched from and merged back to `develop`. |
| `release/*` | Days to weeks | Freeze, stabilize, bump version. Merged to `main` **and** `develop`. |
| `hotfix/*` | Hours to days | Urgent production fix from `main`. Merged to `main` **and** `develop`. |

**Fits when:**
- You ship **versioned** software: a desktop app, a library, a game build, firmware, a mobile app waiting in store review.
- You must support **several versions in production** at the same time.
- Releases are planned events (every few weeks or months).

**Pitfalls:**
- Two permanent branches (`main` + `develop`) that must stay in sync. Double merges, easy to forget one.
- Feature branches tend to live **long**. Integration with other features happens late, in `develop` or even in `release/*`.
- Lots of ceremony for a web service that deploys every day.

> In 2020 Driessen added a note to his own article: for software that is **delivered continuously** (web apps), he recommends a simpler flow such as GitHub Flow instead of GitFlow.

---

### 2. GitHub Flow

Described by **Scott Chacon** (GitHub) in 2011, as a reaction to GitFlow being too heavy for a web app that deploys many times a day.

```
main  ──●──────●──────────●──────●──────────●────   always deployable
         \    /  \       /        \        /
          ●──●    ●──●──●          ●──●───●          feature branch → Pull Request → review → merge → deploy
```

**Rules (simplified):**

1. `main` is **always deployable**.
2. To work on something, create a **descriptively named branch** from `main` (`add-state-tax`).
3. Commit and push often.
4. Open a **Pull Request** early, to get feedback and run CI.
5. After review and green CI, **merge to `main`**.
6. Deploy right after merging (some teams deploy the branch first, then merge).

**Fits when:**
- One version in production: a web app, an API, a microservice.
- You have CI and automated deploys.
- The team is used to Pull Requests.

**Pitfalls:**
- Nothing in the flow forces branches to be **short**. A PR that stays open for two weeks is a long-lived branch with a nicer UI.
- Big PRs get slow, shallow reviews.
- No built-in story for "support version 1.x and 2.x at the same time".

GitHub Flow is basically **trunk-based development with mandatory Pull Requests**. It works well when the PRs are small.

---

### 3. Trunk-Based Development (TBD)

Older than Git itself. Google, Facebook and many others have worked this way for years. Paul Hammant documents it at [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com).

```
                    (release branch, optional: cut, never merged back)
release/1.4               ●────●  (cherry-pick fix from trunk)
                         /
main  ──●──●──●──●──●──●──●──●──●──●──●──●──●──●──●──   everyone integrates here, many times a day
             \  /        \ /
              ●●          ●         (optional: branches that live hours, not days)
```

**Rules:**

- There is **one** branch everyone integrates into: the **trunk** (`main`).
- Developers commit straight to trunk, or use **very short** branches (less than a day, ideally a few hours) with a quick review.
- Trunk is **always releasable**. CI runs on every commit and a red build is fixed first, by everyone.
- Unfinished work is hidden behind **feature toggles**, not kept in a branch.
- Big changes are done with **branch by abstraction**, not with a big branch.
- If you need release branches, you **cut** them from trunk just before release. Fixes are made **on trunk first** and cherry-picked into the release branch. Release branches are never merged back.

**The DORA research** (*Accelerate*, Forsgren, Humble and Kim, 2018, and the yearly *State of DevOps* reports) found that high-performing teams:
- have **three or fewer** active branches at any time,
- merge branches to trunk **at least once a day**,
- don't have code freezes or long stabilization phases.

**Fits when:**
- You want Continuous Integration and Continuous Delivery for real.
- The team has good automated tests and CI is fast (minutes, not hours).
- You can use feature toggles.

**Pitfalls:**
- Without a solid test suite, trunk breaks often and everyone is blocked.
- Feature toggles are debt: remove them as soon as the feature is fully on.
- Needs discipline: small commits, frequent pulls, fix a red build immediately.

---

### 4. Stacked Diffs (Stacked PRs)

Born at **Facebook** with **Phabricator**, and also the natural way of working in **Gerrit** (Google, Android). Today it is used on GitHub with tools like **Graphite**, **ghstack**, **Sapling**, **git-branchless**, or plain Git with `git rebase --update-refs` (Git 2.38+).

The problem it solves: you are working on a feature in small pieces, but each piece **depends on the previous one**. In a normal PR flow you either wait for PR 1 to be reviewed before starting PR 2 (you are blocked), or you put everything in one big PR (slow review).

With stacked diffs you **keep working on top** of your own unreviewed changes, and each piece is reviewed **on its own**.

```
main  ──●─────────────────────────────────────────
         \
          ● PR 1: add TaxRate value object            ← reviewed against main
           \
            ● PR 2: add TaxTable with UT and NV       ← reviewed against PR 1
             \
              ● PR 3: apply tax in OrderCalculator    ← reviewed against PR 2
               \
                ● PR 4: show tax in the order summary ← reviewed against PR 3
```

**How it works:**

1. Each diff is **small and complete** (compiles, tests pass), ideally one [baby step](../baby-steps/baby-steps.md) or a few.
2. Each diff is **reviewed separately**. The reviewer only sees the change of that diff, not the whole stack.
3. When a reviewer asks for a change in PR 1, you fix it and **restack**: the diffs above are rebased automatically.
4. Diffs **land in order** onto trunk: PR 1 merges, PR 2 now targets `main`, and so on.

**Fits when:**
- You already do trunk-based or GitHub Flow, and want **small reviews without being blocked** by them.
- Reviews are slow compared to how fast you write code.
- A feature naturally splits into a chain of dependent steps.

**Pitfalls:**
- Needs tooling or good Git skills (interactive rebase, `--update-refs`). Plain GitHub UI does not help much.
- A tall stack (10+ diffs) that nobody reviews is just a long-lived branch in disguise. Land the bottom of the stack early.
- Changing the base of the stack often means rebasing everything above it.

Stacked diffs is not really a replacement for the other flows. It is a **way of working on top of trunk-based development** (or GitHub Flow) that keeps every unit of review small.

---

## From long to short branches

From left to right, branches get **shorter** and integration gets **more frequent**.

```
GitFlow  ───────►  GitHub Flow  ───────►  Trunk-Based  ───────►  Trunk-Based + Stacked Diffs
long branches      PR per feature         integrate daily        integrate daily, review in tiny pieces
```

---

## How to keep branches short

Short branches don't happen by accident. They need these practices:

### 1. Cut the work thin

Use [Vertical Slicing](../vertical-slicing/vertical-slicing.md). If one slice takes hours, one branch takes hours. If your "story" takes three weeks, no flow will save you.

### 2. Commit small

Use [Baby Steps](../baby-steps/baby-steps.md): red, green, refactor, commit. A branch made of small commits is easy to review, easy to rebase and easy to revert.

### 3. Hide unfinished work behind a feature toggle

Merge code that is **not finished**, but is **switched off**.

```java
public Money totalFor(Order order) {
    Money subtotal = order.subtotal();
    if (featureToggles.isEnabled("state-tax")) {
        return subtotal.plus(taxCalculator.taxFor(order));
    }
    return subtotal;
}
```

- The new code is in `main`, compiled, tested, reviewed.
- Users see nothing until the toggle is on.
- When the feature is fully live, **delete the toggle and the old path**.

(See *Feature Toggles* in the Communication and Infra section of the mentoring path.)

### 4. Branch by abstraction for big changes

Need to replace the whole legacy payment client? Don't open a 6-week branch. Do it on trunk, in steps:

```java
// Step 1: introduce an abstraction over the old code. Merge.
public interface PaymentGateway {
    PaymentResult charge(Payment payment);
}

// Step 2: make the legacy client implement it, callers use the interface. Merge.
public class LegacyPaymentGateway implements PaymentGateway { ... }

// Step 3: build the new implementation next to it, behind a toggle. Merge (many times).
public class StripePaymentGateway implements PaymentGateway { ... }

// Step 4: switch the toggle, watch production. Merge.
// Step 5: delete LegacyPaymentGateway and the toggle. Merge.
```

Every step is a small, safe merge. `main` works at every moment.

### 5. Pull from `main` every day, push to `main` every day

```bash
git switch add-state-tax
git fetch origin
git rebase origin/main      # stay close to main; small conflicts now beat big conflicts later
```

### 6. Review fast

A PR waiting two days for review is a branch living two days. Treat reviews as a priority: small PRs, reviewed within hours. Pairing or mobbing removes the wait completely.

---

## Stacked diffs with plain Git

You don't need special tooling to try it. Git 2.38+ can move a whole stack of branches with one rebase.

```bash
# PR 1
git switch -c tax/1-tax-rate main
# ...code, test, commit
git push -u origin tax/1-tax-rate          # open PR: base = main

# PR 2, on top of PR 1
git switch -c tax/2-tax-table
# ...code, test, commit
git push -u origin tax/2-tax-table         # open PR: base = tax/1-tax-rate

# PR 3, on top of PR 2
git switch -c tax/3-apply-tax
# ...code, test, commit
git push -u origin tax/3-apply-tax         # open PR: base = tax/2-tax-table
```

The reviewer asks for a change in PR 1:

```bash
git switch tax/1-tax-rate
# ...fix, commit
git switch tax/3-apply-tax
git rebase --update-refs tax/1-tax-rate    # moves tax/2 and tax/3 on top of the fix
git push --force-with-lease origin tax/1-tax-rate tax/2-tax-table tax/3-apply-tax
```

PR 1 is merged into `main`:

```bash
git fetch origin
git switch tax/3-apply-tax
git rebase --update-refs origin/main       # whole stack now sits on main
# change the base of PR 2 to main in the UI, push, repeat
```

If PR 1 was **squash-merged**, its original commits are not in `main`, so tell Git to skip them:

```bash
git rebase --update-refs --onto origin/main tax/1-tax-rate tax/3-apply-tax
```

Tip: `git config --global rebase.updateRefs true` makes `--update-refs` the default.

---

## Common smells

- **"I will merge when the feature is finished."** The feature is too big. Re-slice it, or merge behind a toggle.
- **A PR with 2,000 changed lines.** Nobody really reviews it. Split it, or stack it.
- **"Don't touch `OrderService`, I'm refactoring it on my branch."** Your branch is blocking the team. Use branch by abstraction.
- **A code freeze before every release.** Trunk is not trusted. Invest in tests and CI.
- **`develop` and `main` are out of sync** and nobody knows which one is right. Simplify the flow.
- **A 12-diff stack where nothing is merged.** Land the bottom first.

---

## Summary

- **Long-lived branches** delay integration, hide conflicts and turn every merge into a big bang.
- **Short-lived branches** keep merges small, reviews fast and `main` always working.
- **GitFlow**: two permanent branches plus feature, release and hotfix branches. Good for versioned releases. Heavy for continuous delivery.
- **GitHub Flow**: `main` always deployable, one PR per change, deploy on merge. Simple, as long as PRs stay small.
- **Trunk-Based Development**: everyone integrates into trunk at least daily, unfinished work behind toggles. The flow behind high-performing teams.
- **Stacked Diffs**: a chain of tiny dependent PRs reviewed one by one, on top of trunk. Small reviews without waiting.
- What makes all of them work: **vertical slices, baby steps, feature toggles, branch by abstraction and fast reviews.**

**Branch for hours, not for weeks. Integrate before it hurts.**
