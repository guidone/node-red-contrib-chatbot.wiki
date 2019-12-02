From version `0.18.0` all platform specific flags (like the _send message silenty_ and _modify previous message_ in **Telegram**) are moved to the [[Params node|Params-node]].

The reason behind this is 
* unclutter the UI of the generic platform nodes
* be able to specify some parameters (like the _silent message_ in **Telegram**) for all message types
* keep the code base more maintanable for all these kinds of exceptions

Existing flows using the **Telegram**'s _silent message_ and _modify previous message_ should be updated adding a [[Params node|Params-node]], for example to  modify the previous sent message instead of sending a new one, just add a parameter, select platform **Telegram** then select _"Reply to message"_ and then type `{{messageId}}`

![Modify message flow](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/params-node.png)