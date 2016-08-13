## IDE

[Android Studio](https://developer.android.com/studio/index.html) will be the IDE used, since it's available on my primary OS (Ubuntu) and the official IDE for Android development. If you can get the project to load on a different IDE without breaking anything, that's fine too.

### How it should work

- 

### Implementation class diagram stub

![asdasd](http://i.imgur.com/JrO0N9K.png)

### Trivia Format

Trivia questions shall be stored in the following CSV format:

`<question>,<category>,<rightAnswer>[,<wrongAnswer0>,<wrongAnswer1>,<wrongAnswerN>]`

Wrong answers are optional - if no wrong answers are specified, no choices will be given when the question is asked. A hint could be provided, such as the first letter of the answer.