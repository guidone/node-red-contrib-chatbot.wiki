In this example we'll build a chatbot for **Alexa** to turn on the home lights. The chatbot will also ask for the room and the color of the lights and will be smart enough to not ask if these are already specified in the first sentence. The chatbot will also request confirmation for each step (yes, it's overzealous but this is just an example to test the potential).

First some definitions before proceeding:
* **model**: text recognition must be trained with some sentences and variations of the same user's **intent**ion, the more the better. One saved and compiled it will be used at runtime (by **Alexa**) to understand what the user is saying
* **intent**: it's label for a group of training sentences that means a specific intention of the user (for example `switch_lights`)
* **slot**: it's a bit of a sentence that can vary inside a sentence and need to be extracted into a variable (for example the _room_ in the sentence _"switch on the lights in the kitchen"_)
* **slot type**: the allowed values for a slot (for example a date, a number or a predefined list of values)

First thing is to train a model **model** for the intent _switch_lights_, start writing some sentences like

```
switch on the lights
switch lights in the {room}
switch on lights in {color} in the {room}
switch on {room} lights in {color}
``` 
In curly brackets are the slots: as soon as you type the `{` the editor ask to pick up an existing slot or to create a new one. We'll create to new slot: _room_ and _color_.
It's not possible to save the model yet since the two new slots are not assigned to any _slot type_: 
* _color_: select the predefined type _AMAZON.color_
* _room_: create a custom slot type for _room_ with these elements: _kitchen_, _bedroom_, _dining room_, _basement_, _restroom_

Then, to make the example more complex will make both slots required and to be confirmed:

alexa-dialog-1.png

In this way, if not specified in the first sentence, **Alexa** will ask for the slot `room` (make sure to fill in the the _"Alexa speech prompts"_ field under _Slot Filling_) and after that will ask a confirmation (make sure to fill _"Alexa speech prompts"_ field under _Slot Confirmation_ and include the `{room}` slot in the string to have it automatically replaced with the chosen value).

Repeat a similar configuration with the `color` slot.

The **Alexa** chatbot is different compared to other chatbot platforms, the [[Alexa Receiver node|Alexa-Receiver-node]] will only send out message of type [[intent|Intents]] which is the result of the natural language processing of the user's speech, it basically contains:

* the detected intent (in this case we're interested in _switch_lights_
* the extracted slots values (in this case the room and color chosen by the user)
* the confirmation status for each slot (could be 'none', 'confirmed', 'denied')
* the confirmation status of the whole intent (could be 'none', 'confirmed', 'denied')
* the dialog state

So basically when the user says something like "Alexa, switch on the lights", the chatbot will receive a message like

```
{
  payload: {
    type: 'intent',
    variables: {
      room: null,
      color: null
    },
    confirmationStatus: 'none',
    slotConfirmationStatus: {
      room: null,
      color: null
    },
    dialogState: 'started'
  }
}
```



**Alexa** will send an updated intent at the end of every turn, so ideally the conversation will Alexa will be:

```
User: Alexa, switch on the lights
Alexa: In which room?
User: the kitchen
Alexa: Do you confirm the kitchen?
User: yes
Alexa: What color?
User: Blue
Alexa: Do yo confirm color blue?
User: yes
Alexa: Do you confirm to switch on the lights in the kitchen in color blue?
User: yes
```

Yes, it's overzealous, but it's to give the idea.
At each turn and after the user answer, Alexa sends through the callback the updated intent (variable, statuses, etc) and it expects an answer: the calls to the callback are synchronous (the **Express** response object is included in the _originalMessage_) and for this reason the response flow of Node-RED cannot exceed 3000ms or the call time out.

At this point the flow could delegate all the moves to **Alexa** or take control over each single step.

