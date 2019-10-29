Generic template for RedBot nodes:

```javascript
const _ = require('underscore');
const RegisterType = require('../lib/node-installer');
const utils = require('../lib/helpers/utils');
const MessageTemplate = require('../lib/message-template-async');

module.exports = function(RED) {
  const registerType = RegisterType(RED);

  function ChatBotMyNode(config) {    
    RED.nodes.createNode(this, config);
    const node = this;
    this.my_config = config.my_config;

    this.on('input', function(msg, send, done) {
      // send/done compatibility for node-red < 1.0
      send = send || function() { node.send.apply(node, arguments) };
      done = done || function(error) { node.error.apply(node, error, msg) };      
      const chatId = utils.getChatId(msg);
      const messageId = utils.getMessageId(msg);
      const template = MessageTemplate(msg, node);
      
      // do something

      template(content)
        .then(content => {
          send({ 
            ...msg, 
            payload: {
              type: 'my-type',
              content: content,
              chatId: chatId,
              messageId: messageId,
              inbound: false
            }
          });
          done();
        });
    });
  }
  
  registerType('chatbot-my-node', ChatBotMyNode);
};

```
