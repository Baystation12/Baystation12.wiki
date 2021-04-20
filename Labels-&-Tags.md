Issues and Pull Requests will be assigned a series of labels by maintainers to help keep track of different categories of bugs and changes. The following list is a general guideline of what each label represents but is not a set of hard and fast rules.

# Issue Labels
Issue labels are assigned based on the issue described by the author and may be updated with more accurate labels once reproduced or verified by a maintainer. Every issue will have a reproduction status, issue type, and a priority label applied to it by a maintainer. Additional labels may be applied based on the issue.

## Reproduction Status
- [Needs Reproduction :bug:](https://github.com/Baystation12/Baystation12/labels/Needs%20Reproduction%20%3Abug%3A) - Indicates an issue hasn't been tested or confirmed yet by the maintainer.
- [Could Not Reproduce :bug:](https://github.com/Baystation12/Baystation12/labels/Could%20Not%20Reproduce%20%3Abug%3A) - Indicates the maintainer could not reproduce the bug using the steps provided.
- [Could Reproduce :bug:](https://github.com/Baystation12/Baystation12/labels/Could%20Reproduce%20%3Abug%3A) - Indicates the maintainer was able to reliably reproduce the bug.

## Issue Type
- [BYOND issue :bug:](https://github.com/Baystation12/Baystation12/labels/BYOND%20issue%20%3Abug%3A) - Indicates the issue is caused by an internal problem with byond. Generally means the issue is unfixable without a workaround or update to byond itself.
- [Bug :bug:](https://github.com/Baystation12/Baystation12/labels/Bug%20%3Abug%3A) - General bug label, meaning undesired, unintended, or unexpected behavior in the code. Pretty much everything will probably have this one.
- [Oversight :bug:](https://github.com/Baystation12/Baystation12/labels/Oversight%20%3Abug%3A) - Indicates an oversight instead of a bug. Technically functioning as written (or even intended), but not desirable due to unforeseen effects in other aspects of the game. Examples could include changes to damage and health systems that result in some mobs being extremely tanky.
- [Runtime Error](https://github.com/Baystation12/Baystation12/labels/Runtime%20Error) - Assigned by the runtime bot. These are errors that occurred in runtime during a round and are automatically posted.

## Priorities
Priorities are a general organizational label to help contributors determine where to focus when helping resolve bugs.
- [Priority: High ⚠](https://github.com/Baystation12/Baystation12/labels/Priority%3A%20High%20%E2%9A%A0) - Game breaking or potentially game-breaking. Things that crash the server, crash clients, render the game unplayable for people, or otherwise have a massively detrimental effect. May also be used for issues determine needing immediate fixing.
- [Priority: Medium](https://github.com/Baystation12/Baystation12/labels/Priority%3A%20Medium) - Non-game breaking issues that prevent or hinder certain functionality required for general play. I.e., complete inability to use a specific item or command needed to start the engine or perform medical. Also covers instances of issues that can cause the removal of a player from the round through otherwise avoidable death.
- [Priority: Low](https://github.com/Baystation12/Baystation12/labels/Priority%3A%20Low) - Non-game breaking issues that prevent or hinder certain functionality not required for general play. I.e., a specific item doesn't work but isn't required for key components to the game or has a functioning counterpart.
- [Priority: Trivial](https://github.com/Baystation12/Baystation12/labels/Priority%3A%20Trivial) - Any issues that don't fit into the above categories. Typically things that have no impact on the game - Grammatical errors, cosmetic issues, basic QOL issues, etc.

## Other Labels
These other labels may be applied as deemed relevant by a maintainer.
- [Adminbus](https://github.com/Baystation12/Baystation12/labels/Adminbus) - The issue was caused by an admin or dev doing things that aren't normally possible in the game. Typically involves the usage of var editing or build mode.
- [Grammar and Formatting](https://github.com/Baystation12/Baystation12/labels/Grammar%20and%20Formatting) - The issue describes grammar, spelling, or general text/HTML formatting issues.
- [Map](https://github.com/Baystation12/Baystation12/labels/Map) - Indicates the issue is in a .dmm file and requires map edits to fix.
- [Sound](https://github.com/Baystation12/Baystation12/labels/Sound) - Indicates the issue is audio related.
- [Sprites](https://github.com/Baystation12/Baystation12/labels/Sprites) - Indicates the issue is in a .dmi file and requires icon edits to fix, or is an issue in the definition of icon vars and icon update calls.

# Pull Request Labels
Pull requests are given a series of labels for categorization purposes and notifications to other maintainers of actions needed on merge, or reasons not to merge.

## Categorization Labels
These labels are generally tied to the labels used for changelog generation and are generally assigned by maintainers or a bot in tandem with author-provided changelogs. See the [Automatic changelog generation](https://github.com/Baystation12/Baystation12/wiki/Automatic-changelog-generation) page for more details on changelogs.
- [Admin](https://github.com/Baystation12/Baystation12/labels/Admin) - Contains changes that affect administration. Tied to the `admin` changelog tag.
- [Balance/Rebalance ](https://github.com/Baystation12/Baystation12/labels/Balance%2FRebalance) - Contains changes intended to adjust the balance of game mechanics. Tied to the `balance` changelog tag, but could also be paired with the Tweak label for smaller-scale passes.
- [Feature](https://github.com/Baystation12/Baystation12/labels/Feature) - Adds new functionality to the game. Tied to the `rscadd` changelog tag.
- [Fix](https://github.com/Baystation12/Baystation12/labels/Fix) - Fixes a bug, error, issues, etc. Tied to the `bugfix` changelog tag.
- [Grammar and Formatting](https://github.com/Baystation12/Baystation12/labels/Grammar%20and%20Formatting) - Fixes existing grammar or text/HTML formatting issues. Tied to the `spellcheck` changelog tag.
- [Map](https://github.com/Baystation12/Baystation12/labels/Map) - Contains changes to .dmm files or code within specific map directories. Tied to the `maptweak` changelog tag.
- [Refactor](https://github.com/Baystation12/Baystation12/labels/Refactor) - Contains a refactor, rewrite, overhaul, etc of existing functionality. Usually doesn't include any player-facing changes, and isn't tied to a changelog tag.
- [Revert/Removal ](https://github.com/Baystation12/Baystation12/labels/Revert%2FRemoval) - Reverts a previous PR or removes existing functionality. Tied to the `rscdel` changelog tag.
- [Sound](https://github.com/Baystation12/Baystation12/labels/Sound) - Contains changes to sound/music files, how sounds/music are handled, or what sounds/musics are played in a given circumstance with no other associated tweaks. Tied to the `soundadd` and `sounddel` changelog tags.
- [Sprites](https://github.com/Baystation12/Baystation12/labels/Sprites) - Contains changes to .dmi files or to existing `icon_state` vars with no other associated tweaks. Tied to the `imgadd` and `imgdel` changelog tags.
- [Tools](https://github.com/Baystation12/Baystation12/labels/Tools) - Contains updates to files in the `tools/` directory.
- [Tweak](https://github.com/Baystation12/Baystation12/labels/Tweak) - Contains general changes to existing code. Tied to the `tweak` changelog tag.

## Do Not Merge Labels
These labels indicate there is one reason or another to not merge the pull request.
- [Awaiting Lore (DNM) ✎](https://github.com/Baystation12/Baystation12/labels/Awaiting%20Lore%20%28DNM%29%20%E2%9C%8E) - The contents of the PR require review and approval from a relevant lore maintainer. This label is removed once a lore maintainer has given their approval.
- [Has Dependencies](https://github.com/Baystation12/Baystation12/labels/Has%20Dependencies) - The PR relies on changes from other PRs or updates that have not been merged/applied yet.
- [Needs Changelog (DNM)](https://github.com/Baystation12/Baystation12/labels/Needs%20Changelog%20%28DNM%29) - Contains player-made changes that need to be documented in a changelog, or the changelog isn't accurate to the current state of changes. See [Automated changelog generation](https://github.com/Baystation12/Baystation12/wiki/Automatic-changelog-generation) for more details.
- [Needs Map Clean (DNM)](https://github.com/Baystation12/Baystation12/labels/Needs%20Map%20Clean%20%28DNM%29) - Contains edits to .dmm files that have not been run through a map merger/cleaner. See [Setting up mapmerge 2](https://github.com/Baystation12/Baystation12/wiki/Setting-up-mapmerge-2) for more details.
- [Needs Squash (DNM)](https://github.com/Baystation12/Baystation12/labels/Needs%20Squash%20%28DNM%29) - PR contains multiple commits that need to be squashed together before approval. See [Squashing](https://github.com/Baystation12/Baystation12/wiki/Squashing) for more details.
- [Needs 513 (DNM)](https://github.com/Baystation12/Baystation12/labels/Needs%20513%20%28DNM%29) - The PR requires updating the server to byond version 513 before it can be merged, typically due to relying on new built-in procs or functionality not available in 512.
- [Do Not Merge](https://github.com/Baystation12/Baystation12/labels/Do%20Not%20Merge) - General DNM flag for cases not covered by other DNM labels.

## Status Labels
These indicate a general status of a pull request.
- [Awaiting Author](https://github.com/Baystation12/Baystation12/labels/Awaiting%20Author) - The maintainer is waiting for a response or update from the author before proceeding with a review or merge.
- [Last Chance :hourglass_flowing_sand:](https://github.com/Baystation12/Baystation12/labels/Last%20Chance%20%3Ahourglass_flowing_sand%3A) - The pull request has not been given approval by a maintainer and will either be reviewed and approved, or closed.
- [Merge Conflicts ☠](https://github.com/Baystation12/Baystation12/labels/Merge%20Conflicts%20%E2%98%A0) - Has merge conflicts that need to be resolved.
- [Ready for Review](https://github.com/Baystation12/Baystation12/labels/Ready%20for%20Review) - The pull request has been updated since the last review and is ready for re-review.
- [Stale ⚰️](https://github.com/Baystation12/Baystation12/labels/Stale%20%E2%9A%B0%EF%B8%8F) - The PR has not been updated and appears to have been abandoned. Generally, these are closed within 24-30 days of the label being applied if there are no further updates in that time.
- [Work In Progress](https://github.com/Baystation12/Baystation12/labels/Work%20In%20Progress) - Deprecated in favor of Github's 'Draft PR' system. Indicates the PR is currently a work in progress and not yet ready for final review.

## Merge Reminders
These labels exist as general reminders that specific actions are required before or after merging the PR.
- [Config Update](https://github.com/Baystation12/Baystation12/labels/Config%20Update) - Contains changes that will require updating the server's configuration files after merge. These PRs may be delayed in merging as only some maintainers have the access required to make the configuration changes.
- [Database changes ⚠](https://github.com/Baystation12/Baystation12/labels/Database%20changes%20%E2%9A%A0) - Contains changes that will require updating the server's database after merge. These PRs may be delayed in merging as only some maintainers have the access required to make the database changes.
- [Test Merge :heavy_check_mark:](https://github.com/Baystation12/Baystation12/labels/Test%20Merge%20%3Aheavy_check_mark%3A) - This PR is intended to be merged for a trial run on live, typically to be reverted after the trial run. Tied to the `experiment` changelog tag.
- [Update Wiki after Merge](https://github.com/Baystation12/Baystation12/labels/Update%20Wiki%20after%20Merge) - The wiki should be updated to reflect the changes made in the PR after merge. The author may be requested to have a wiki page ready to copy over before the PR will be approved for larger changes.