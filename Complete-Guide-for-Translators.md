I am looking for translators!
If you enjoy using my application or would like to make your first contribution to someone else's project, and you speak language, that is not yet included in Counter For Messenger, keep on reading!

Since v1.1.0 I have added multi-language support for my application, so it is time to access wider audience.

For now (09.01.2023) only polish and english languages are supported. I wish that my app would be more accessible for people from another countries. So if you are interested in translating my app, here's a guide how to do it.

Forking project and choosing your language tag
First thing you have to do, is to make a fork of my project. You can do that, by clicking this icon on your screen:

![image](https://user-images.githubusercontent.com/50967586/211420070-0b33124d-99a8-4f4d-817c-2ba355d9d5e3.png)

Then, a clone of my project will appear in your profile. It will be named after your username, e.g.: User/CounterForMessenger.

After successfully cloning my project, navigate to this specific location in files:

![image](https://user-images.githubusercontent.com/50967586/211420230-c7cac808-569a-4e87-a072-82edc90676bb.png)

As you can see on the picture, there are two folders named: language/LC_MESSAGES.

So what now?

Choose a language that you want to translate to. Then go to this site: [Oracle Language Tags](https://www.oracle.com/java/technologies/javase/java8locales.html) and find your language.

For polish, language tag is pl-PL, for american english language tag is en-US and so on.

Now, create copy of one the already existing folder (I recommend using english), and put chosen langauge tag in lower case.

For example, German language translation file, would be named as follows: de-DE/LC_MESSAGES.

Now you are fully prepared to translate created folder and file in it.

Translating Guidelines
When you open one of the files (I will use english in order to explain), you will notice specific pairs under file and line of code:
```po
#: Main.py:17
msgid "Ładowanie..."
msgstr "Loading..."

#: Main.py:23
msgid "Ładowanie konwersacji 0/"
msgstr "Loading conversation 0/"

#: Main.py:59 Main.py:246
msgid "Czat Prywatny"
msgstr "Chat"

#: Main.py:61 Main.py:248 Main.py:266
msgid "Grupa"
msgstr "Group"

#: Main.py:93
msgid "znaleziono: "
msgstr "found: "
...
```

There are three main things, that you need to follow:

Do not change the first value after msgid, only the value after msgstr!
You shouldn't change the value after #:, as it stays the same for every language.
Edit only strings with Main.py title (to 190 line).
Also, be aware, that I code on daily basis, so it is possible that you may have outdated version of source file. But don't worry - we will resolve conflicts in differencies in files together.

Now it's time to translate every single value according to template you have copied. You don't need to change anything in code, as it will be automated for detecting new translation files.

Creating a pull request
After you completed your translation, you need to create a pull request for me to review it. If everything will be good, your language will become avaiable in next update!

In order to create a new pull request, after commiting changes to your new translation file, go to main page of your fork (that's where README.md is shown) and just simply click Compare & pull request:

![Zrzut ekranu 2023-01-09 233458](https://user-images.githubusercontent.com/50967586/211421805-cf9461cc-4d89-43ee-8afb-12556c6fb500.png)


And that's it! Congratulations, you have become a contributor for my project! You will be included in contributors panel in my project.

Thank you very much!