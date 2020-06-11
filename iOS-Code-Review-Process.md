This document contains rules and highly-recommended suggestions for the team members.

# Rules
The rules written in this section are restrictive. Every team member should respect them as much as possible.

- Ideally, PR has less than 500 lines of codes. It is important for the reviewers, who aren't active workers on the project, or are junior developers, to understand what it does and be able to give feedbacks to the owner. If PR exceeds 1000 lines of codes, it can be rejected and ask for its owner to divide it.
- If the owner needs to divide his/her task into the smaller PRs, he/she uses `stacked PRs` so that the reviewers can see the task progress.
- When PR is opened, the owner should set his/her co-workers in the same project as reviewers, and others as assignees.
- The reviewer doesn't request changes for the issues which aren't in the scope of PR. However, they can be pointed so that the owner might refactor/fix them later.
- A request change/comment which doesn't include any explanation can be ignored by the owner. Links to the team documents, articles, Github or Stackoverflow are considered as an explanation.
- The reviewer doesn't need to address the same issue everywhere he/she sees it. He/She can write the feedback pointing one of the many issues, and it is the responsibility of the owner to fix it everywhere in PR.
- The owner marks the comment by 'Resolve Conversation' if he/she has fixed it, if he/she won't fix it, he/she should write an explanation so that the reviewer won't think that his/her review is worthless.
- Every team member is responsible to review PR. However, if it is approved by someone, then others can pass it, but it is beneficial to you to review the code of your co-workers, learn from them.
- If more than one developer are working on the same project, then PR(s) must be approved by the co-workers in the project.
- PR has to be approved by one reviewer at least. However, if PR contains the critical changes, which requires an immediate test release, and no one is available for a quick-check, then PR can be merged without an approval. It is the responsibility of the owner to write a comment about the reason, and inform the reviewers so that the review can be made later.
- The owner is allowed to merge PR after it is approved. However, if a review finishes and requests changes after PR is approved, then it is owner's responsibility for what to do with the requests. He/She should decide the necessary action:
    - It can be fixed immediately.
    - A ticket can be opened to fix it later.
    - It can be ignored completely.
- The owner is allowed to merge PR if it is not reviewed for 1 day.
- The owner isn't responsible for a review made after 1 week if its PR had already been merged.
- Only the owner can merge PR(s).


# Suggestions
The suggestions written in this section are highly recommended. It will help team members to have a healthy code review process.

- The code review must be the last phase of the collaborated work; therefore, PR review can't be the time to discuss the implementation details. If the next task in the project contains a concept that is new to the developer or some architectural decisions, that should be discussed with other team members beforehand, everyone should handshake on the matter to be implemented, no surprise on reviewing PR. The team huddle is a good place to discuss those things.
- The owner should think of how he/she will arrange his/her PRs and divide the task into small and reasonable parts.
- The owner should first review his/her code before sending PR.
- The reviewer shouldn't spend too much time understand what PR does. If it is too complicated or hard to follow, both parties should discuss issues on face to face or via Zoom. The result of the discussion must be added to PR as a comment so that it could help other reviewers to clear their similar questions and keep the review time short.
- Writing explanatory comments about your approach either directly in the project or in PR would be helpful to the reviewers.
- Adding visuals such as screenshots, gifs, or screen recordings into PR would be helpful to the reviewers to understand how it works actually.
- Instead of writing "Let's do it in this way", the reviewer should add comments that encourage more discussions.
- PR doesn't have to be perfect or cover all comments/issues to be merged. Perfectionism might expand the review time and damp the owner's enthusiasm. So if it is enough to be merged, then it should be merged.
- Regarding the matter above, it is expected to request changes in the first round of PR review process. However, it shouldn't expanded second or more rounds unless there is something critical to be fixed. The minor changes shouldn't block PR to be merged. Those should absolutely be pointed out by the reviewers but they let the owner merge PR and fix minor issues later.
- The team should have rules about the code styling, syntax formatting, shared tools/frameworks which the team members agree on. These rules should be well-documented. After a rule is written in these documents, then all members are responsible to obey those in their code. After that, the reviewer can point these documents as a reference in his/her review, and expect from the owner to fix them. The team should aim to automatize those rules as much as possible.
- In a review, the reviewer should inspect the code in the eyes of the owner, not with the mindset of what I would do to solve the problem.
- The reviewer shouldn't force himself/herself to write a comment about PR. Sometimes, everything is just good to go.
- The reviewer might think to add some motivating comments to the nice solutions. It will encourage the developer to rethink what he/she does, or try new things. It will be nice especially for junior developers.
- The reviewer should ask himself/herself before writing a feedback:
    - Is it necessary?
    - Is it correct?
    - Is it polite?


# Slack Channel

iOS team has a channel named **ios-pr-reviews** on Slack. It is an informatory channel like a web notification to notify that a PR is opened/merged. 

In order to subscribe opened/merged notifications, just enter the below commands on Slack:

```
/github subscribe {repo}
/github unsubscribe {repo} issues commits statuses deployments public releases
```