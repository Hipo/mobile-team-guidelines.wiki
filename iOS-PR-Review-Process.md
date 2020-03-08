
# iOS PR Review Process

This document contains rules and decided issues for our new PR Review Process.

# Common Rules
- Some issues should be discussed on face to face or via Zoom if it needs discussion. The last decision after the discussion should be added to the PR as a comment.
- Everything does not have to be perfect for a PR to be merged. If a PR is enough or OK, it can be merged and review process should not be long.
-  A PR should has less than 500 lines of codes. It will be rejected if it is longer than 1000 lines of codes.
- A reviewer should understand what is the purpose of the code written.
- To make it easier for everyone, we will discuss for everyone about what they are going to work on each week. Code Review will be the last part of the work that is done together.
- A PR has to be approved by at least one reviewer to merge.
- We need to create a document about style guide, syntax, formatting to decide an implementation way for each of them. So, we can refer to the document while we are reviewing a PR. Until this document is completed, we should note these while reviewing each PR and discuss on huddles to create this document.
- It is okay to write request changes for the first round of a PR but it shouldn't be continued to other rounds if it is not very critical. Small things shouldn't be a blocker for a PR to be merged. PR can be approved and comments can be added to fix later. Added comments for this case can be ticketed by review to be fixed later.
- Only the reviewee is responsible to merge PRs.

**PR Review Process:**
- It is a responsibility for every team member to review the PRs.
- If more than one person are working on the project actively, PR has to be approved by others in the project.
- After a PR is opened, team members should be assigned for review.
- After a PR is opened, it will be seen in the **ios-pr-reviews** channel on Slack. Team members should add decided emojis to state whether they can review the PR. (See **Emojis** section)
- A PR can be merged in a day after it is approved by at least one team member. It a comment is added after it is approved, the person who opens the PR should decide to the necessary action. (Opening ticket, fixing directly or ignoring completely.)
- If no one can review the PR or an immediate release is required, it should be stated on the channel and opened ticket for review. For the opened tickets, decided review time is 1 week for the reviewer. Reviews that are completed after 1 week will be invalid.

# For the Reviewer
- While reviewing a PR, instead of thinking as this is the way I would solve this problem, reviewer need to review the code in the way of person who wrote the code.
- Reviewer shouldn't include the issues that are not included in the PR into the ’ın içeriğine dahil olmayan These might be noted or ticketed to be refactored later.
- Instead of writing "Let's do this in this way", we need to add comments that enables more discussions and provides more explanation.
- Reviewer can link documentations, GitHub or Stackoverflow in needed places while writing a comment.
- Reviewer does not have to comment on every PR. Everything might be OK with a PR.
- If an issue is detected, we need to check if it affects other places before we mention about the issue as a requested change.
- Reviewer can add motivating comments to the nice solutions and codes.
- While adding a comment, Reviewer should check whether:
	- Is the feedback necessary?
	- Is the feedback correct?
	- Is the feedback polite?
- If a request needed to be addressed more than one place, instead of writing it on everyhere, it should be added once as a comment and mentioning that it should be fixed in other places.

# For the Reviewee
-  We need to think about how to cut the work into small PRs before we start to it.
-  If a requested change will not be fixed, it should be explained with its reasons. If it is fixed, it should be marked as Resolve Conversation.
- Reviewee need to review the PR before opening in diff section of GitHub.
- While opening a PR, explaining how it works and how you approach the issue in needed places might be good for reviewers.
- Reviewee need tor add a screenshot, gif or screen recording if a UI change is added to PR. If the screen is not a new screen, before and after screenshots should be added.
- If we need to open different PRs for a task, it should be a stacked PR.

# Slack Channel

The person who leads the project has to subscribe the repository to the **ios-pr-reviews** channel on Slack.
Subscription commands are:
- **/github subscribe repo**
- **/github unsubscribe repo issues commits statuses deployments public releases**

After these commands, every PR opening and merging notifications will be on this channel for the subscribed repository.

# Emojis
People in the channel should add an emoji to the opened PR messages to state that they will review, they reviewed and they could not review.

Decided emojis are:
- I could not review: :see_no_evil:
- I will review: :bomb:
- I reviewed: :boom:

A person can only state one emoji at a time. So, it is expected to remove :bomb:  after completion of PR Review.  
You should state your :see_no_evil: or :bomb: emojis in two hours after the PR review is requested.