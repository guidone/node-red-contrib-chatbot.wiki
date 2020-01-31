When the model is trained and loaded into the flow, `NLP.js Process` can be used to analyze the sentences from the users

![Train model](https://raw.githubusercontent.com/guidone/node-red-contrib-chatbot/master/docs/images/nlp-process.png)

If, for example, the user writes _"Turn on lights in the kitchen"_, the output of the `NLP.js Process node` will be

```
{
 payload: {
   type: 'intent,
   intent: 'switch.on',
   isFallback: false,
   language: 'en',
   variables: {
     room: 'kitchen'
   }
 }
}
```

The output of the `NLP.js Process node` can be chained directly to a `Context node` to store the extracted variables in the chat context.
