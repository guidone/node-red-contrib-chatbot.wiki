_Directives_ are the way to instruct the **Alexa** devices how to behave in some situation, for example in a [multi-turn dialog](https://developer.amazon.com/docs/custom-skills/dialog-interface-reference.html).

The most used directives are:

* _EndSession_ to terminate a session (for example to complete a dialog without giving any response to the user except a confirmation sound) or 
* _Dialog.Delegate_ to delegate to **Alexa** how to handle a multi-turn dialog with the user

Types of directive

| Name | Description |
| --- | --- |
| endSession | Terminate the dialog with just a simple confirmation sound |
| Dialog.Delegate | Let **Alexa** decide the next step in a multi-turn dialog (depends on the bot Model) |
| Dialog.ElicitSlot | Instruct **Alexa** to ask the user for a required slot of the intent, need to be chained with a `Alexa Speech node` |
| Dialog.ConfirmSlot | Instruct **Alexa** to ask the user to confirm a previuosly selected slot of the intent, need to be chained with a `Alexa Speech node` |
| Dialog.ConfirmIntent | Instruct **Alexa** to ask the user to confirm a intent, need to be chained with a `Alexa Speech node` |

In order to create a directive programmatically in a upstream Function node:

```javascript
msg.payload = {
  directiveType: 'Dialog.ConfirmSlot',
  slot: 'my-slot'
};
return msg;
```

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| directiveType | string | Type of directive. One of _endSession_, _Dialog.Delegate_, _Dialog.ElicitSlot_, _Dialog.ConfirmSlot_, _Dialog.ConfirmIntent_ |
| slot | string | The slot to confirm or elicit |


![Alexa](https://img.shields.io/badge/platform-Alexa-blue.svg?colorB=23cbfd)