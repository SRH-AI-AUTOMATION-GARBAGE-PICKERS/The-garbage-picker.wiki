# Team Picker — Workflow

---

## 1. Our workflow: GitHub Flow

**Rule in one sentence:** every task gets its own branch, every change goes through a pull request, `main` always works.

```
main     ●────────●──────────●────────●      ← always working, protected
          \      /  \       /
branch     ●──●─●    ●──●──●
        12-gripper  15-lidar-scan             ← one branch per card
```

### Why GitHub Flow and not the others

| Workflow | How it works | Decision |
|---|---|---|
| **GitHub Flow** | `main` + one short branch per task, merged by pull request | ✅ **Chosen.** Simple, one card = one branch = one PR, `main` stays stable for demos |
| Git Flow | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | ❌ Built for versioned releases. Too many branches for 8 sessions |
| Trunk-based | Everyone commits to `main` directly, protected by automated tests | ❌ We have no automated tests on robot code — one bad push breaks everyone before a demo |
| Forking | Everyone works in their own copy of the repo | ❌ Made for open source. We all have write access already |

---

## 2. Git basics — what the commands do

```
 Your laptop                                         GitHub
┌────────────────┬──────────────┬──────────────┐    ┌──────────────┐
│ Working folder │ Staging area │ Local repo   │    │ Remote repo  │
│ (your files)   │ ("the box")  │ (history)    │    │ (origin)     │
└────────────────┴──────────────┴──────────────┘    └──────────────┘
        │  git add  →  │  git commit →  │   git push  →   │
        │              │                │   ← git pull    │
```

| Command | What it does |
|---|---|
| `git clone <url>` | Download the repo to your laptop (once) |
| `git status` | Show what changed and what is staged |
| `git add <file>` | Put a change into the staging area (choose what goes into the next commit) |
| `git commit -m "msg"` | Save a snapshot **on your laptop only** — nobody else sees it yet |
| `git push` | Upload your commits to GitHub |
| `git fetch` | Download others' commits without changing your files |
| `git pull` | `fetch` + `merge`: download and mix others' changes into your files |
| `git checkout -b <name>` | Create a new branch and switch to it |
| `git checkout <name>` | Switch to an existing branch |
| `git merge <branch>` | Bring the changes of another branch into the current one |

> **Remember:** a commit is only on your laptop. It exists for the team only after `git push`.

---

## 3. The board (*Project boarder*)

| Column | Meaning | Who moves the card |
|---|---|---|
| **Backlog** | All items, ordered by priority | PO adds and orders |
| **Ready** | Planned for this sprint, has an owner and a yes/no check | Team in sprint planning |
| **In progress** | Someone is working on it now (max 2 cards per person) | The owner |
| **In review** | PR is open, waiting for a review | The owner |
| **Done** | PR merged, check passed, meets the Definition of Done | Automatic on merge / issue close |

**Fields on every card:** Assignee · Sprint (S1–S8) · Sensor/part (camera / LiDAR / arm / wheels / none) · Priority

**Labels**

| Label | Use for |
|---|---|
| `sensor:camera` · `sensor:lidar` · `arm` · `drive` | Items that need a robot part |
| `safety` | Safety protocol, e-stop, battery |
| `docs` | Robot sheet, laptop list, protocols |
| `interface` | Interface contract with Scout |
| `question-for-customer` | Questions only Tim can answer — PO takes them to the customer slot |

**Rules**
- One card = one owner. A card without an owner does not leave **Ready**.
- Every card has a **yes/no check**. "Worked on navigation" is not a check. "Picker reaches a given point within 15 cm in 4 of 5 runs" is.
- A card in **Done** links to evidence (commit, PR, photo, video, bag file).
- One question to the customer = one issue, so it can be closed when answered. Write the answer in the issue before closing.

---

## 4. Creating a ticket (issue)

1. Board → **+ Add item** → type title → **Convert to issue** → repository *The-garbage-picker*
   *or* repo → **Issues → New issue → Backlog item**
2. Fill in the template:
   - **Title:** what the robot/team can do afterwards — *"Picker opens and closes the gripper on command"*
   - **Check (yes/no):** *"Gripper opens and closes 5 of 5 times via ROS 2 topic"*
   - **Sensor/part needed:** camera / LiDAR / arm / wheels / none
3. Set **Assignee**, **Labels**, **Sprint**.
4. Big item → split with **Create sub-issue**.

---

## 5. Working on a task — step by step

```bash
# 1. Start from the newest main
git checkout main
git pull

# 2. Create your branch: <issue-number>-<short-name>
git checkout -b 12-gripper-test

# 3. Work, then commit small and often
git add <files>
git commit -m "feat: add gripper open/close node (#12)"

# 4. Push your branch (first time with -u)
git push -u origin 12-gripper-test
```

5. GitHub → **Compare & pull request** → fill in the PR template → write `Closes #12`.
6. Move the card to **In review** and ask one teammate to review.
7. Reviewer approves → owner clicks **Squash and merge** → **Delete branch**.
8. Card moves to **Done** automatically. Update your local main: `git checkout main && git pull`.

### Naming

| What | Format | Example |
|---|---|---|
| Branch | `<issue>-<short-name>` | `12-gripper-test`, `20-safety-protocol` |
| Commit | `<type>: <what changed> (#issue)` | `docs: add ClawPi parts list (#7)` |

| Commit type | Use for |
|---|---|
| `feat` | New feature / new ROS 2 node |
| `fix` | Bug fix |
| `docs` | Documentation, protocols, robot sheet |
| `test` | Tests, measurements |
| `chore` | Config, cleanup, `.gitignore` |

---

## 6. Pull requests and reviews

- **Nobody pushes directly to `main`** — branch protection is on. *(Exception: the lab protocol, see §8.)*
- Every PR needs **1 approval** from someone who did not write it.
- One card = one PR. Keep PRs small.
- The reviewer checks:
  - [ ] The card's yes/no check is met
  - [ ] It meets the Definition of Done
  - [ ] It builds (`colcon build`) if code changed
  - [ ] Evidence is linked
  - [ ] No build files, bag files or passwords
- Review in the same session. Don't leave PRs waiting until next week.

---

## 7. When two people change the same file

**Different files** → Git combines them automatically.

**Same file, different lines** → Git merges automatically on `git pull` / `git merge main`. ✅

**Same file, same line** → **merge conflict.** Git writes both versions into the file:

```yaml
<<<<<<< HEAD
speed: 0.3          ← your version
=======
speed: 0.5          ← their version
>>>>>>> main
```

**Fix it on your branch:**
```bash
git checkout main
git pull
git checkout 12-gripper-test
git merge main
# open the file, talk to the other person, keep the correct version,
# delete the <<<<<<< ======= >>>>>>> lines
git add <file>
git commit
git push           # the PR updates, conflict is gone
```

VS Code shows conflicts with buttons: *Accept Current / Accept Incoming / Accept Both*.

**Push rejected?** (`! [rejected] … fetch first`) → someone pushed before you. Run `git pull` (or `git merge main` on your branch), then push again. **Never** use `git push --force` on a shared branch.

**How to avoid conflicts**
1. `git pull` before you start working.
2. Short branches — merge within the same session.
3. Say in the stand-up which files you will touch.
4. Commit and push small changes often.
5. Stuck for more than 10 minutes → ask Vlad.

---

## 8. Sprint rhythm (one session = one sprint)

| Step | What happens on GitHub |
|---|---|
| **Stand-up** | Each person: task (card), outcome, blockers |
| **Customer slot** | PO adds new requirements and change requests to **Backlog** (first change request comes in S5) |
| **Work blocks** | Cards move Ready → In progress → In review → Done |
| **Sprint review** (10 min) | Show **Done** cards and the robot result. Customer: accepted / not accepted |
| **Retro + planning** | Went well / went wrong / we change → protocol. Next cards to **Ready**, one owner each, due next session |
| **Protocol hand-in** | Scrum Master commits `protocols/SN.md` **before the session ends** |

### The lab protocol
- File: `protocols/S1.md` … `protocols/S8.md` — **lowercase** folder `protocols/`.
- Template: *AI and Autonomous Systems Lab — Lab Protocol Template*.
- Names **every** member, also absent ones ("absent").
- One line per person: task (card link), what I did, outcome (**done / partly / not done**), evidence link.
- **Commit time = hand-in time. Late protocol = 0 points.**
- Because of this, the Scrum Master may commit `protocols/SN.md` **directly to `main`** at the end of the session — no PR needed.
- Every member checks their own line before the commit.

---

## 9. Repository structure

```
The-garbage-picker/
├── README.md
├── WORKFLOW.md                 ← this file
├── DEFINITION_OF_DONE.md
├── protocols/                  ← S1.md … S8.md
├── docs/
│   ├── robot.md                ← ClawPi parts (from the Hiwonder wiki)
│   ├── laptops.md              ← which laptops run ROS 2 Humble
│   ├── safety.md               ← our safety protocol (checked by Tim)
│   └── interface-contract.md   ← agreement with Scout, versioned v1, v2, …
├── src/                        ← ROS 2 packages
├── .gitignore
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── backlog-item.md
    │   └── customer-question.md
    └── pull_request_template.md
```

### What does NOT go into Git
- `build/`, `install/`, `log/` — ROS 2 build output (in `.gitignore`)
- Bag files (`.db3`, `.mcap`) and videos — upload to the shared drive, put the **link** in the protocol
- Passwords, Wi-Fi keys, API keys

---

## 10. Interface contract with Scout

- Lives in `docs/interface-contract.md` with a version number (v1, v2, …).
- Defines how Scout tells Picker where the cubes are: topic/service names, message types, coordinate frame, accuracy.
- Changes only when **both teams** agree. Every change raises the version.
- The protocol states which version we used that session (S1–S2: "none yet").

---

## 11. Setup checklist (once per member)

- [ ] GitHub account, member of *SRH-AI-AUTOMATION-GARBAGE-PICKERS*
- [ ] Access to the board *Project boarder*
- [ ] Git installed, name and email set:
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  ```
- [ ] Repo cloned: `git clone https://github.com/SRH-AI-AUTOMATION-GARBAGE-PICKERS/The-garbage-picker.git`
- [ ] First practice PR made following §5 (counts as your first commit for S1)

### Admin settings (once, by the repo owner)
- [ ] Tim Garbe added with **Maintain** role (org repo)
- [ ] Branch protection / ruleset on `main`: require PR, 1 approval, no force push
- [ ] Board workflows on: *Item closed → Done*, *Pull request merged → Done*
- [ ] Labels from §3 created

---

## 12. Cheat sheet

| I want to… | Command |
|---|---|
| Get the repo | `git clone <url>` |
| Update main | `git checkout main && git pull` |
| New branch for card #12 | `git checkout -b 12-short-name` |
| See what changed | `git status` · `git diff` |
| Save work | `git add <files>` → `git commit -m "type: message (#12)"` |
| Upload | `git push` (first time: `git push -u origin <branch>`) |
| Get newest main into my branch | `git merge main` (after updating main) |
| Undo changes to a file | `git restore <file>` |
| Unstage a file | `git restore --staged <file>` |
| See history | `git log --oneline` |
