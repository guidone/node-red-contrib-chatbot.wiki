Get, set or delete an element in the chat context.

The chat context is a volatile namespace for variables related to the current chat user, some variables are predefined (like _firstName_, _lastName_, _topic_, _chatId_, etc).
  
Tipically this node is used to manually set the _topic_ of the user before or after entering a `RiveScript node` or to store the extracted variables of an [[intent message|Intent message]].

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| command | string | Operation to do on the context: _get_, _set_, _delete_, _intent_ |


This node is available for all platforms.