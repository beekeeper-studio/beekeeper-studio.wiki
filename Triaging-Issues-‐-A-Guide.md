Oh hi, if you're reading this and you're not [Matthew](https://github.com/rathboma), then likely Matthew has roped you in to helping out with customer support and triaging new issues.

That's great! Thanks for helping out. Let's talk about how to evaluate new issues.

## New Issues

When someone opens an issue on the Beekeeper Studio repository they *should* use one of the [issue templates](https://github.com/beekeeper-studio/beekeeper-studio/issues/new/choose), which means it will be a `BUG`, `FEATURE`, or `QUESTION`. Let's talk about how to handle each of these in turn.

When a bug or feature looks legitimate, you should apply the `accepted` label, and either the `bug` or `enhancement` labels. If you asked for more information from the user, apply the `need more info` label.

### Triaging new Bugs

Bugs are bad. If someone reports a serious bug we want to work on it right away. However many bugs are not serious, or maybe not even bugs at all, but opinions on how stuff should work, feature requests in disguise, or sometimes dozens of small requests.

**Your job**: Figure out if it's a real bug, how to replicate it, and whether it should be worked on immediately or not.

#### What we need for all real bugs:

- What version of the application the user is using, and on what OS (eg 4.1.10 on Windows 11)
- If relevant, what database type and version they are using (eg PostgreSQL 8.1.2)
- A way to reliably replicate the bug. This can be a set of instructions (click this, click that), or some SQL to run to create specific data, or set things up.
- Some indication of severity, this might not be provided by the user, you might have to decide this.

##### Some good bug examples
- [This SQL generation bug for PSQL 15](https://github.com/beekeeper-studio/beekeeper-studio/issues/1612)
- [Interval sorting](https://github.com/beekeeper-studio/beekeeper-studio/issues/1466) - All information was provided here without any help from the BKS team, great user
- [Unable to type in app after closing a tab](https://github.com/beekeeper-studio/beekeeper-studio/issues/875) - This is a great example of following up with a user to get instructions
- [Binary data display](https://github.com/beekeeper-studio/beekeeper-studio/issues/1155) - after some back and forth the user provided code examples, expectations on what they wanted, and a use case.








