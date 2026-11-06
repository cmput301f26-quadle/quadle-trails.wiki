# Sprint Planning

Weekly sprint plans for Project Part 3. Each sprint lists the tasks, who owns them, the time estimated and spent, and when they were finished. Meeting decisions are in [Meeting Logs](https://github.com/cmput301f26-quadle/quadle-trails/wiki/Meeting-Logs).

---

## Sprint 1: Planning and project skeleton
**Dates:** Oct 26 – Nov 1, 2026

**Sprint goal:** Turn the Part 2 design (backlog, CRC cards, storyboards) into a runnable app skeleton, so every member can build their Part 3 stories in their own package without merge conflicts.

| Task | Owner | Est. time | Time spent | Status | Done on |
|---|---|---|---|---|---|
| Choose the 30 halfway stories and split them by category (Discovery, Campsite management, Lottery, Waitlist, Identity/Profile, App shell & Admin) | Whole team | | | Done | Oct 22 (Meeting 3) |
| Build the project skeleton: Kotlin + Jetpack Compose app, theme, data models from the CRC cards, repository interfaces with fake versions and sample data, `AppContainer`, navigation split per package, placeholder screens with an owner header on every file | Zainab | | | Done | Oct 26 |
| Align the skeleton with the wiki (class names match the CRC cards, screens match the storyboards) | Zainab | | | Done | Oct 26 |
| Review and merge the skeleton (PR #61) | Chitkarsh | | | Done | Oct 27 |
| Meet the TA: sprint plans, aim for 31 stories as a buffer, approve the wow factor options | Chitkarsh | | | Done | Oct 29 (Meeting 4) |
| Pull the skeleton, create a feature branch and read their own package before Sprint 2 | Each member | | | Done | Nov 1 |

### Sprint 1 review
- **Finished:** the skeleton is on `main`. Every package has an owner, so members can work in parallel.
- **Carried into Sprint 2:** all user story implementation (first story commits on Nov 3).
- **Decided for Sprint 2:** complete 31 stories (one extra as a buffer), with unit tests, intent tests and KDoc for every class.
