Here a some opinionated tricks to develop a chatbot with **RedBot**

### Use link nodes
Shield your senders/receivers nodes with some `Link nodes` in order to minimize the number of senders/receivers in your flow. In case you'll change the configuration, you don't have to go through every node.

### Different versions of answers
With [[Message node|Message-node]] it's possible to specify different message versions, they will be chosed randomly. This makes your chatbot less _robotic_ and more human.

## Use subflows
Complex flows can be rearranged in sub-flows, this is useful to unclutter your chatbot and keep the complexity under control while it grows.
When you spot a topic that your chatbot is able to handle, group the nodes into a sub-flow with one input and two outputs, the first one will see the output message in case the sub-flow is handle it, otherwise the message will go through the second output.

In this way you can chain complex sub-flows together and handle a final "I didn't understand" message in case none of them was able to give an answer.
