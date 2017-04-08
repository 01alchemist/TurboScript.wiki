# Simple rules
1. Keep it simple
2. You may use [waffle](https://waffle.io/01alchemist/TurboScript) to track project
2. Take any tasks from backlog or create your own favorite feature
3. Create a wiki page for new critical features so new members can understand it well
4. Since TurboScript born to enhance JavaScript, create JavaScript friendly syntax or language features
5. Another important thing is TurboScript is about maximum speed therefore choose speed over all other things

# Branching
We are using [waffle](https://waffle.io/01alchemist/TurboScript) to track project. waffle’ll move an issue to **`in progress`** and assign it to you if you reference it in the branch name? 
Just put the issue number at the end of the branch name with a `#` in front of it. You may use prefix like `bug-fix` or `feature` in branch name to identify the type easily.

Here are some example branch names:

```
bug-fix-something#123
bug-fix-something-username/repo#123  (issue in another repo)
feature-something#123
```

📋 ⚠️ We are not using **`gitFlow`** but if you are a big fan of it, you'll need to follow these [directions](https://intercom.help/waffleio/faq/waffle-workflow/is-there-any-way-to-move-an-issue-in-progress-without-manually-drag-and-dropping-it-on-my-waffle-board).

# Pull Request
If your Pull Request is related to an existing Issue on the [waffle](https://waffle.io/01alchemist/TurboScript) board, you can connect them together. Just say **`connects to #2550`** or **`closes #2550`** in the PR description. [Read more»](https://intercom.help/waffleio/automatic-work-tracking/auto-work-tracking-basics/recommended-workflow-using-pull-requests-automatic-work-tracking)