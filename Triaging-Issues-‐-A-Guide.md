Oh hi, if you're reading this and you're not [Matthew](https://github.com/rathboma), then likely Matthew has roped you in to helping out with customer support and triaging new issues.

That's great! Thanks for helping out. Let's talk about how to evaluate new issues.

> For non-native English speakers: We use the word 'triage', as used in World War 1 and beyond. It means to evaluate something/someone (wounded) to understand the problem and prioritize a resolution (surgery). It is used heavily in the medical field, but also used for stuff like customer support requests, or in any other situation where work needs evaluating and prioritizing.

## Moderating Behavior

Before solving any issues, the most important thing is ensuring that all participants are professional and courteous. This is the #1 most important thing. This applies to you, and everyone else interacting with the issues or PRs.

By *everyone*, I mean everyone - you should be very professional and courteous, but we also have a [code of conduct](https://github.com/beekeeper-studio/beekeeper-studio/blob/master/code_of_conduct.md). This is for everyone.

As a member of the Beekeeper Studio team you have more responsibilities than other community members. You are not only abiding by the code of conduct, but representing the project, and the company. You should be friendly and helpful, even when you are frustrated or annoyed.

If a community member is acting against the code of conduct, if you are comfortable you can ask them to correct their behavior. Probably it's better to contact Matthew and he will do it. Negative and discriminating conduct can come in many forms. We will not take it. I'm happy to ban people, even if they're a big shot CEO.

## Workflow

- Look for all issues without a `label`. Triage these first. They are your 'new issues'
- Look for all issues with a `needs more info` label. Did the user provide more information? Follow up, but close after a month of no response.
- Look through existing bugs and features, can some be closed?



## New Issues

When someone opens an issue on the Beekeeper Studio repository they *should* use one of the [issue templates](https://github.com/beekeeper-studio/beekeeper-studio/issues/new/choose), which means it will be a `BUG`, `FEATURE`, or `QUESTION`. Let's talk about how to handle each of these in turn.

When a bug or feature looks legitimate, you should apply the `accepted` label, and either the `bug` or `enhancement` labels. If you asked for more information from the user, apply the `need more info` label.

### BUG triage

Bugs are bad. If someone reports a serious bug we want to work on it right away. However many bugs are not serious, or maybe not even bugs at all, but opinions on how stuff should work, feature requests in disguise, or sometimes dozens of small requests.

**Your job: Figure out if it's a real bug, how to replicate it, and whether it should be worked on immediately or not.**

Feel free to rewrite the title to make it more clear.

#### What we need for all real bugs:

- What version of the application the user is using, and on what OS (eg 4.1.10 on Windows 11)
- If relevant, what database type and version they are using (eg PostgreSQL 8.1.2)
- A way to reliably replicate the bug. This can be a set of instructions (click this, click that), or some SQL to run to create specific data, or set things up.
- Some indication of severity, this might not be provided by the user, you might have to decide this.

#### Well triaged bug examples
- [This SQL generation bug for PSQL 15](https://github.com/beekeeper-studio/beekeeper-studio/issues/1612)
- [Interval sorting](https://github.com/beekeeper-studio/beekeeper-studio/issues/1466) - All information was provided here without any help from the BKS team, great user
- [Unable to type in app after closing a tab](https://github.com/beekeeper-studio/beekeeper-studio/issues/875) - This is a great example of following up with a user to get instructions
- [Binary data display](https://github.com/beekeeper-studio/beekeeper-studio/issues/1155) - after some back and forth the user provided code examples, expectations on what they wanted, and a use case.

### FEATURE triage

Feature requests are amazing! Through these requests we get a great sense of what the community needs, or what they are frustrated about when using the app. Unfortunately, not all feature issues are created equal, some are really bugs in disguise, others are just questions, some are TOO GOOD and contain many feature requests.

**Your Job: Make sure it is a single feature request. Get a clear, written understanding of *why* the user needs the feature (what problem are they trying to solve?). If a feature runs against the principles of the app - it's also your job to mark the feature as `won't fix`.**

#### What we need for feature requests

- What the user is trying to accomplish
- Why they want to do it
- What they think will solve their problem (this is usually the only thing they talk about initially)
- A screenshot, mock-up, or other visual thing to illustrate what they'd like.

When you have what you need, mark the feature as `accepted` and add the `enhancement` label. If we won't do it, close the issue and add the `won't fix` label. If if's a duplicate, link to the duplicate issue and close it.

Always say something nice when closing an issue to explain it to the user. They might not agree with you, but it's always good to explain what you are doing and why.

Feel free to rewrite the title to make it more clear.

#### Well triaged feature examples

These are harder than bug requests. Some are really obvious, some are not. There's a lot of personal judgement here.

- [A simple feature request](https://github.com/beekeeper-studio/beekeeper-studio/issues/1257)
- [This is really a bug report](https://github.com/beekeeper-studio/beekeeper-studio/issues/1259)
- [Closing an issue nicely](https://github.com/beekeeper-studio/beekeeper-studio/issues/179)
- [Closing an issue nicely](https://github.com/beekeeper-studio/beekeeper-studio/issues/1497)

### QUESTION Triage

This is easier. If it's a real question, answer it, and close the issue. If really a bug or feature, feel free to rewrite the title.


