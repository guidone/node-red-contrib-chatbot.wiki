An _entity_ is the variable part of the utterance, it can be detected and stored in a context variable and used later in the flow. Some entities are predefined (like numbers, dates, etc) while other can be defined, for example a chatbot that is able to understand a sentence like `I want to buy 3 apples` should have an intent with the utterance `I want to by %number% %fruit%`.
In this example the entity _number_ is built-it, while the entity _fruit_ should be defined with the `NLP.js Entity` and should include all kind of fruits with optional aliases (apple, orange, grape, etc).

![Entity](https://raw.githubusercontent.com/guidone/node-red-contrib-chatbot/master/docs/images/nlp-entity.png)

Built-in entities are: _email_, _ip_, hashtag, phonenumber, url, number, ordinal, percentage, age, currency, date, duration.