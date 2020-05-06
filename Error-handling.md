The **Node-RED**  `Catch all node`  will intercept any relevant error raised by the receivers/senders.
This might be useful to take appropriate actions based on the chat user (*chatId*). The error payload will be:

```javascript
{
  chatId: 1234,
  code: 403, // error code, it depends on the platform
  description: 'Forbidden: bot was blocked by the user',
  error: ... // original error object
}
```