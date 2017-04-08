# Simple rules
1. Keep it simple
2. You may use [waffle](https://waffle.io/01alchemist/TurboScript) to track project
2. Take any tasks from backlog or create your own favorite feature
3. Create a wiki page for new critical features so new members can understand it well
4. Since TurboScript born to enhance JavaScript, create JavaScript friendly syntax or language features
5. Another important thing is TurboScript is about maximum speed therefore choose speed over all other things

# Branching
We are using [waffle](https://waffle.io/01alchemist/TurboScript) to track project. waffle’ll move an issue to **`in progress`** and assign it to you if you reference it in the branch name? 
Just put the issue number at the beginning of the branch name with a `-` or `_` behind it or anywhere else in the branch name with a `#` in front of it.

Here are some example branch names:

```
123-fix-bug
bug-fix#123
bug-fix-username/repo#123  (issue in another repo)
```

📋 ⚠️  if you're using slashes in your branch names for issues in the same repo (eg: feature/featureName), you'll need to follow these [directions](https://intercom.help/waffleio/faq/waffle-workflow/is-there-any-way-to-move-an-issue-in-progress-without-manually-drag-and-dropping-it-on-my-waffle-board).

# Pull Request
If your Pull Request is related to an existing Issue on the [waffle](https://waffle.io/01alchemist/TurboScript) board, you can connect them together. Just say **`connects to #2550`** or **`closes #2550`** in the PR description. [Read more»](https://intercom.help/waffleio/automatic-work-tracking/auto-work-tracking-basics/recommended-workflow-using-pull-requests-automatic-work-tracking)