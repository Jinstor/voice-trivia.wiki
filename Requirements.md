# Global
## IDE

[Android Studio](https://developer.android.com/studio/index.html) will be the IDE used, since it's available on my primary OS (Ubuntu) and the official IDE for Android development. If you can get the project to load on a different IDE without breaking anything, that's fine too.

## Trivia Sources (package bluepizza.voicetrivia.questions.sources)

### Links to actual trivia sources

* [OpenTDB](http://opentdb.com/api_config.php)
* [This awesome guy's Excel files from Reddit](https://www.reddit.com/r/trivia/comments/3wzpvt/free_database_of_50000_trivia_questions/)
* [Some old IRC wiki](https://web.archive.org/web/20150418134735/http://www.irc-wiki.org/Category:Trivia_questions#Where_can_I_get_these_funky_new_questions.3F)
* [MoxQuizz](http://moxquizz.de/download.html)

### How it should work

- Multiple sources of trivia questions should be

### Implementation class diagram stub

![asdasd](http://i.imgur.com/JrO0N9K.png)

### Trivia Format

Trivia questions shall be stored in the following CSV format:

`<question>,<category>,<rightAnswer>[,<wrongAnswer0>,<wrongAnswer1>,<wrongAnswerN>]`

Wrong answers are optional - if no wrong answers are specified, no choices will be given when the question is asked. A hint could be provided, such as the first letter of the answer.