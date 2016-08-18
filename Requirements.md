# 1. Global
## 1.1 IDE

[Android Studio](https://developer.android.com/studio/index.html) will be the IDE used, since it's available on my primary OS (Ubuntu) and the official IDE for Android development. If you can get the project to load on a different IDE without breaking anything, that's fine too.

## 1.1 Coding Conventions

[Google's conventions](https://google.github.io/styleguide/javaguide.html) will be followed, more importantly the naming conventions in section 5 on that page.

# 2. Top-Level Architecture

![potato](http://imgur.com/4a2g3jx.png)

# 3. Utility (package bluepizza.voicetrivia.util)

The utility package contains every class that is not specific to Voice Trivia use cases or cannot be categorised in any other package within the project.

# 4. Trivia Questions (package bluepizza.voicetrivia.questions)

This is the core of the application; the classes of the objects that are created by the triviasources package and used by triviaengine package are in here: (there isn't much here, right now)

![waffles](http://imgur.com/wPtppBI)

# 5. Trivia Sources (package bluepizza.voicetrivia.questions.sources)

## 5.1 Links to actual trivia sources

* [OpenTDB](http://opentdb.com/api_config.php)
* [This awesome guy's Excel files from Reddit](https://www.reddit.com/r/trivia/comments/3wzpvt/free_database_of_50000_trivia_questions/)
* [Some old IRC wiki](https://web.archive.org/web/20150418134735/http://www.irc-wiki.org/Category:Trivia_questions#Where_can_I_get_these_funky_new_questions.3F)
* [MoxQuizz](http://moxquizz.de/download.html)

## 5.2 How it should work

- The trivia sources package will be responsible for managing trivia sources: loading questions from sources, pre-loading questions and providing the means to interface with various types of sources.
- Users of this package will be able to load, save and later modify the trivia sources file. 
- Using a TriviaSourceManager, users would be able to load into memory a number of trivia questions. TriviaSourceManager will also let users select which sources from which to take trivia.
- Trivia sources will come mainly from local CSV files. It will be possible to predownload trivia coming from a web source. The files will be stored in the sources/ directory under the directory returned by [getExternalFilesDir()](https://developer.android.com/reference/android/content/Context.html#getExternalFilesDir(java.lang.String)).
- There will be default trivia sources files embedded within the application that will be generated when the sources/ directory doesn't exist.
- This package should provide an easily accessible static method or field that contains all available sources without loading them. Each source should be easily loaded on demand (hint: CSV trivia sources should be a class with a method for loading the questions by reading the file)

## 5.3 Trivia Format

Locally stored questions shall be stored in the following CSV format:

`"<question>",<category>,"<rightAnswer>","<wrongAnswer0>","<wrongAnswer1>","<wrongAnswerN>"`

* Commas should be allowed inside quotation marks and not be part of the CSV format as they may appear in questions.
* Wrong answers are optional - if no wrong answers are specified, no choices will be given when the question is asked. A hint could be provided, such as the first letter of the answer.

## 5.4 Implementation class diagram stub

_(Keep in mind that this is not set in stone)_

![asdasd](http://imgur.com/EfzNRQS.png)

These two classes are not part of bluepizza.voicetrivia.questions.sources, but rather bluepizza.voicetrivia.questions. However, they are needed for this part of the project:

* **TriviaQuestion**: Contains the definition of a question, including the string of the question as well as its answers. It will provide methods to generate a shuffled list of answers.

* **AnswerSet**: A shuffled list of answers, returned by TriviaQuestion.generateAnswerSet()

These classes are part of bluepizza.voicetrivia.questions.sources:

* **TriviaSource**: The base class for all sources of trivia questions. Provides an abstract interface for acquiring trivia questions.

* **PreloadedTriviaSource**: A trivia source consisting of predownloaded questions from an online source.

* **CSVTriviaSource**: A trivia source consisting of a CSV file.

* **ExcelTriviaSource**: A trivia source consisting of an Excel file. (though this class could be scrapped if we took Excel files and first converted them into CSV)

* **OpenTDBTriviaSource**: OpenTDB provides a handy web method for generating some random questions, this would be for it.

* **TriviaSourceManager**: Manages available trivia sources and lets the user generate a list of trivia questions based on the selected sources.

# 6. Trivia Engine (package bluepizza.voicetrivia.triviaengine)

Here is how a single player game would flow:

![pie](http://imgur.com/YSPu38O.png)

...And how a sequential multiplayer game would flow:

![chocolate](http://imgur.com/JTIlhqK.png)

# 7. User Interface (package bluepizza.voicetrivia.ui)

Not much to say for now, though here is a statechart diagram of how I am envisioning it:
![bbqribs](http://imgur.com/hVak8ba.png)