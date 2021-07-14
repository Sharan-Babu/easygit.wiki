Welcome to the easygit documentation 🤓.

This Wiki page explains how the `easygit` library works.
The main file to lookout for is `easygit.py` within the `easygit` directory. 

Dependencies:
* _colorama_ - A library that lets you print colored text in the terminal.
* _wit_ - Python SDK for [Wit.ai](https://github.com/wit-ai/pywit) - NLP Engine.

***


`Easygit` class implements all the required functionality. It is initialized with an optional access token. You can retrieve your own token by creating an account in Wit.ai if you wish to.
Let us go over the various parts of this class:
* `__init__`: Initialization of the class. We create a Wit client by instantiating a Wit object with the corresponding access token. Here, we also have a class variable called `intent_list` which holds the names of all the intents. Finally, we call the `init()` method which enables all `colorama` functionality thereby enabling us to see colored text in the terminal.

* `query()`: Takes 'text' as input parameter. User input/query is passed to this method. This query is sent to Wit.ai which returns the associated intent. We can use this to return the most appropriate result to the user. The functions used within have been discussed later. Internet connection is required for the above process. The code may return an error if an active internet connection isn't available, so we wrap this part of the code in a `try..except` block.

* `process()`: Takes an input parameter called 'text'. The intent retrieved from the _query()_ method is sent to this function if the intent is present in the class variable discussed earlier called _'intent_list'_ since the response can be directly returned from within the code. The functions `green_print()`, `red_print()`, `magenta_print()`, and so on are used to print colored output using the _colorama_ library.

* `get_result()`: This function is called with an _'intent_name'_ if the intent isn't directly present in the class variable _'intent_list'_. In this situation, we retrieve text in the file called [`new_intents.txt`](https://github.com/Sharan-Babu/easygit/blob/main/easygit/new_intents.txt). Using this, we can search for potential intent matches and if found, return the corresponding response. Here, the `requests` module has been used to retrieve the latest text from the URL and `find()` method to find the index in the string where the required intent was found.

* `interactive()`: Uses functions discussed so far to start an interactive session in the terminal. 