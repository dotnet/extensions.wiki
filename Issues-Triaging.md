Triaging an issue is a multi-step process that is collaboratively performed by the several teams working in this codebase and our issue bot. The teams run different triages based on the "area" issue type. Whilst all attempts are made to triage incoming issues and pull-requests as soon as possible, some issues or proposals may take longer to triage, for example, when the feature area owner is not around. Goal of triaging is to set expectation of what will happen to your issue. For example, after your feature request was triaged, you know whether the team plans to tackle the issue, or whether the issue is best tackled by the community.

## Requesting Information

If an issue lacks information that we need to understand the issue, we assign the "**waiting-author-feedback** 📭" label. The bot is monitoring all issues labeled "**waiting-author-feedback** 📭". If we don't receive the needed information within **14** days, the bot will add another label - "**no-recent-activity** 💤". If another **7** days pass without the feedback, the bot closes the issue.



## Categorizing Issues

### Labels

Labels are used quite extensively in the repo. Some labels represent areas of functionality, some - act as markers of business flows, and some act as indicators to the team and the community about the state of an issue or a pull-request.

For example, the most common labels you likely to encounter:

Label | Description
--|--
[untriaged](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3Auntriaged) | The team is yet to triage the issue
[waiting-author-feedback 📭](https://github.com/dotnet/extensions/labels/waiting-author-feedback%20%3Amailbox_with_no_mail%3A) | There is a missing information or there are unanswered questions
[waiting-on-team](https://github.com/dotnet/extensions/labels/waiting-on-team%20%3Awave%3A) | There are questions to or outstanding actions that are waiting for the team's input
[help wanted](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3A%22help%20wanted%22) | Good issue for external contributors
[api-suggestion](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3Aapi-suggestion) | Early API idea and discussion, it is NOT ready for implementation
[api-ready-for-review](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3Aapi-ready-for-review) | The proposed API was reviewed by the team, and it is sent to the API Review Board
[api-approved](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3Aapi-approved) | API was approved, it can be implemented
[servicing-consider](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3Aservicing-consider) | The fix is deemed as meeting the servicing requirements, and presented to the servicing committee
[servicing-approved](https://github.com/dotnet/extensions/issues?q=is%3Aopen+label%3Aservicing-approved) | The fix is approved by the servicing committee for servicing

### Milestones

In addition to milestones representing our iterations and releases, we have three milestones with special meaning.

Milestone | Description
--|--|
`<Current release milestone>`<br/>(e.g., `7.0 Preview5`) | Issues that the team is committed to fix in the given milestone. 
`<Current release>`<br/>(e.g., `.NET 7.0`) | Issues that the team plans to address in the given release.<br/>This commitment is the team's "best attempt", and despite all the best efforts this may not happen.
[`Backlog`](https://github.com/dotnet/extensions/milestone/5) | The team is in favor of implementing the feature request/fix the issue.<br/>However, due to ongoing priorities these aren't expected to be worked on in the current release.

## "Help wanted" issues

Despite all the best efforts the team is able to work only on so many issues, which means that some issues do not meet the bar for the team's backlog. If the team feels that an issue may generally be useful, the team would consider community contributions addressing these issues. Such issues are marked as "**help wanted**".

Any member of the community is welcome to volunteer to work on a fix, and, in this case, the issue will be assigned to the volunteer. If the issue hasn't attracted a volunteer within **120 days**, the bot will add another label - "**no-recent-activity** 💤". If another **60 days** pass without an assigned volunteer, the bot closes the issue.