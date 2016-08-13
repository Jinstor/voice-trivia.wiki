# 1. Global
## 1.1 IDE

[Android Studio](https://developer.android.com/studio/index.html) will be the IDE used, since it's available on my primary OS (Ubuntu) and the official IDE for Android development. If you can get the project to load on a different IDE without breaking anything, that's fine too.

## 1.1 Coding Conventions

[Google's conventions](https://google.github.io/styleguide/javaguide.html) will be followed, more importantly the naming conventions in section 5 on that page.

# 2. Trivia Sources (package bluepizza.voicetrivia.questions.sources)

## 2.1 Links to actual trivia sources

* [OpenTDB](http://opentdb.com/api_config.php)
* [This awesome guy's Excel files from Reddit](https://www.reddit.com/r/trivia/comments/3wzpvt/free_database_of_50000_trivia_questions/)
* [Some old IRC wiki](https://web.archive.org/web/20150418134735/http://www.irc-wiki.org/Category:Trivia_questions#Where_can_I_get_these_funky_new_questions.3F)
* [MoxQuizz](http://moxquizz.de/download.html)

## 2.2 How it should work

- The trivia sources package will be responsible for managing trivia sources: loading questions from sources, pre-loading questions and providing the means to interface with various types of sources.
- A persistent file will contain the definition of all available sources (AKA the trivia sources file); this file will not contain actual questions, but the necessary information to use those sources to acquire questions. Ideally, this would be an XML file.
- There will be a default trivia sources file embedded within the application that will be generated if the application notices that it doesn't exist.
- Users of this package will be able to load, save and later modify the trivia sources file.
- Trivia sources will either be from a local file (CSV) or through internet. It shall be made possible to predownload trivia from internet sources in advance and convert them into a local trivia source.

## 2.3 Implementation class diagram stub

![asdasd](http://i.imgur.com/JrO0N9K.png)

TriviaQuestion: Contains the definition of a question, including the string of the question as well as its answers. It will provide methods to generate a shuffled list of answers.

AnswerSet: A shuffled list of answers, returned by TriviaQuestion.generateAnswerSet()

## 2.4 Trivia Format

Locally stored questions shall be stored in the following CSV format:

`<question>,<category>,<rightAnswer>[,<wrongAnswer0>,<wrongAnswer1>,<wrongAnswerN>]`

Wrong answers are optional - if no wrong answers are specified, no choices will be given when the question is asked. A hint could be provided, such as the first letter of the answer.