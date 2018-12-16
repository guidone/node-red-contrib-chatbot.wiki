In this example we'll build a chatbot for **Alexa** to turn on the home lights. The chatbot will also ask for the room and the color of the lights and will be smart enough to not ask if these are already specified in the first sentence. The chatbot will also request confirmation for each step (yes, it's overzealous but this is just an example to test the potential).

First some definitions before proceeding:
* **model**: text recognition must be trained with some sentences and variations of the same user's **intent**ion, the more the better. One saved and compiled it will be used at runtime (by **Alexa**) to understand what the user is saying
* **intent**: it's label for a group of training sentences that means a specific intention of the user (for example `switch_lights`)
* **slot**: it's a bit of a sentence that can vary inside a sentence and need to be extracted into a variable (for example the _room_ in the sentence _"switch on the lights in the kitchen"_)
* **slot type**: the allowed values for a slot (for example a date, a number or a predefined list of values)

First thing is to train a model **model** for the intent _switch_lights_, start writing some sentences like

```
switch lights in the {room}
switch on lights in {color} in the {room}
switch on {room} lights in {color}
``` 
In curly brackets are the slots: as soon as you type the `{` the editor ask to pick up an existing slot or to create a new one. We'll create to new slot: _room_ and _color_.
It's not possible to save the model yet, the two new slots are not assigned to any _slot type_: 
* _color_: select the predefined type _AMAZON.color_
* _room_: create a custom slot type for _room_ with these elements: _kitchen_, _bedroom_, _dining room_, _basement_, _restroom_

