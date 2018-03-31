Here a some opinionated tricks to develop a chatbot with **RedBot**

### Use link nodes
Shield your senders/receivers nodes with some `Link nodes` in order to minimize the number of senders/receivers in your flow. In case you'll change the configuration, you don't have to go through every node.

![Link nodes](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/best_practice_shield.png)

### Message versions
With [[Message node|Message-node]] it's possible to specify different message versions, they will be chosen randomly. This makes your chatbot less _robotic_ and more human.

### Use sub-flows
Complex flows can be rearranged in sub-flows, this is useful to unclutter your chatbot and keep the complexity under control while it grows.
When you spot a topic that your chatbot is able to handle, group the nodes into a sub-flow with one input and two outputs, the first one will see the output message in case the sub-flow is handle it, otherwise the message will go through the second output.

In this way you can chain complex sub-flows together and handle a final "I didn't understand" message in case none of them was able to give an answer.

![Chain sub-flows](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/best_practice_chains.png)

### Use _topic_
Use the _topic_ variable of the [[chat context|Chat-context]] to redirect the incoming messages to specific branches of your flow that can handle the specific requests based on the intention of the user.
For example when the user types _"what's up"_, it can lead to some generic answers in case it's the first message, but - for example - if the user is booking an hotel room, it could mean _"what is the status of the booking/what do you need to complete it"_. In this case the [[Rules node|Rules-node]] is your best friend.

### Log missed sentences

A good chatbot requires constant tweaking and traing, for this reason is important to log all sentences from the users that are not well interpreted by the parser nodes, use the [[Log node|Log-node]] to dump the inbound message to a file in a format suitable for a log.

![Chain sub-flows](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/best_practise_logs.png)
