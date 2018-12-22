Get, set or delete an element in the chat context.

The chat context is a volatile namespace for variables related to the current chat user, some variables are predefined (like _firstName_, _lastName_, _topic_, _chatId_, etc).
  
Tipically this node is used to manually set the _topic_ of the user before or after entering a `RiveScript node` or to store the extracted variables of an [[intent message|Intent message]].

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| command | string | Operation to do on the context: _get_, _set_, _delete_, _intent_ |
| fieldType | string | Type of field to set. Required for command: _set_. Can be: _str_, _num_, _bol_, _json_. |
| fieldValue | string | The value to be set. Required for command: _set_ |
| fieldName | string | The name of the chat context variable. Required for command: _set_, _get_, _delete_ |



This node is available for all platforms.