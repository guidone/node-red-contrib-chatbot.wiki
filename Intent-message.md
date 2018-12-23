The `intent` message type is the result of nodes like [[Dialog flow|Dialogflow-node]], [[Alexa Receiver node|Alexa-Receiver-node]] and [[Recast node|Recast-node]], to control the flow based on the intent can be used a [[Rules node|Rules-node]] or a plain `Function node`.

The keys of the _intent_ payload:

| Name | Type |Description |
| --- | --- | --- |
| intent | string | The name of the intent |
| isFallback | boolean | If it's the fallback intent. Only for _Dialogflow_ |
| variables | object | Extracted variables from the intent |
| answer | string | The answer string suggested by NLP. Only for _Dialogflow_ |
| confirmationStatus | string | The confirmation status of the intent. Can be: _none_, _confirmed_, _denied_. Only for _Alexa_ |
| dialogState | string | The status of the dialog. Can be: _started_, _in_progress_, _completed_. Only for _Alexa_ |
| slotConfirmationStatus | object | The confirmation status for each variable (slot) of the intent, key is the name of the variable, value is the stats that can be: _none_, _confirmed_, _denied_. Only for _Alexa_ |
