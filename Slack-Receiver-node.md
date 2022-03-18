There are two way of connecting to Slack: with WebSockets or with web hooks. The first one is reccomended since it doesn't require any use of reverse proxies like **ngrok** 

## With WebSocket

1. Go to your [Slack apps dashboard](https://api.slack.com/) and click on _Create New App_
2. Select _From app manifest_ and paste this code
```yaml
display_information:
  name: MySlackApp
features:
  app_home:
    home_tab_enabled: false
    messages_tab_enabled: true
    messages_tab_read_only_enabled: false
  bot_user:
    display_name: MySlackApp
    always_online: true
oauth_config:
  scopes:
    bot:
      - channels:history
      - channels:join
      - chat:write
      - chat:write.customize
      - commands
      - im:history
      - users:write
      - files:read
      - files:write
settings:
  event_subscriptions:
    bot_events:
      - message.channels
      - message.im
  interactivity:
    is_enabled: true
  org_deploy_enabled: false
  socket_mode_enabled: true
  token_rotation_enabled: false
```
then select the Workspace to install the app to, go through all steps and finally click on _Create_


## With web hooks

1. **Slack** API talks to **Red-Bot** via a https callback (a self signed certificate is not enough). 
We'll use [ngrok](https://ngrok.com/) to create a https tunnel for our local **Node-RED** instance. Install it, then open a shell window and run

```
ngrok http 3001
```

You should get something like

![ngrok](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/facebook-1.png)

Grab the https address you get, something like _https://123123.ngrok.io_, this is the base url that points back to your **Node-RED** instance.

**Warning** _Slack API_ libraries are not compatible with the stack of middlewares used by **Node-RED**, for this reason the **Slack** webhooks in **RedBot** run in a separate _Express_ server on a different port (the default one in 3001).
Keep in mind that in production it's needed to open the firewall in order to expose this port.

2. Go to your [Slack apps dashboard](https://api.slack.com/) and click on _Create New App_
3. Select _From app manifest_ and paste this code
```yaml
display_information:
  name: MySlack WebHook
features:
  app_home:
    home_tab_enabled: false
    messages_tab_enabled: true
    messages_tab_read_only_enabled: false
  bot_user:
    display_name: MySlack WebHook
    always_online: true
oauth_config:
  scopes:
    bot:
      - channels:history
      - channels:join
      - chat:write
      - commands
      - files:read
      - files:write
      - im:history
      - users:write
      - chat:write.customize
settings:
  event_subscriptions:
    request_url: https://123456.ngrok.io/slack/events
    bot_events:
      - message.channels
      - message.im
  interactivity:
    is_enabled: true
    request_url: https://123456.ngrok.io/slack/events
  org_deploy_enabled: false
  socket_mode_enabled: false
  token_rotation_enabled: false
```
Replace the _123456.ngrok.io_ domain with the one got in _step 1_
4. Get the **Signing Secret** in section _Basic Information_ under _App Credentials_
5. Get the **Bot Token** in section _Oauth & Permissions_ under _OAuth Tokens for Your Workspace_: click in _Install To Workspace_ and get the  generated _Bot User OAuth Token_
6. Un-check _Use WebSocket_






![Create App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-1.png)



Next attach a chat bot to the app

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-2.png)

You will need to add some scopes in order to get the **Bot User OAuth Access Token**, click on _Review Scopes to Add_ and then _Add OAuth scope_: select at list _chat_write_ and the on the green button _Install App to Workspace_.

Click _Allow_ in the following screen and you finally get the **Bot User OAuth Access Token**

![Bot Token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-bot-token.png)

Go back to the _Basic Information_ tab and grab the **Signing Secret** 

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-signing-secret.png)

Now it's time to create a connection in the `Slack Receiver node` using the **Bot User OAuth Access Token** and **Signing Secret** and deploy the **Node-RED** flow. This will run a local server able to receive callbacks from **Slack**.

Switch back to app configuration in **Slack** and setup some callbacks:

Register and event callback in order to receive messages and other events from the chatbot. Click on _Event subscriptions_ on the sidebar, enable events and use the **ngrok** url for _Request URL_ `_https://123123.ngrok.io/events_`

![Event Subscription](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-event-subscription.png)

Be sure to replace _https://123123.ngrok.io_ with the base url you got when ngrok was launched, also pay attention to use the same port of the server: the default is 3001 and in this demo environment **ngrok** redirects 80 to 3001 so it's ok not to specificy anything in _Request URL_ (that might be different in production environment).

Register an interaction callback in order to receive the anwers to interaction elements in the chatbot (dialogs, postback buttons, etc). Click on _Interactivity & Shortcuts_ on the sidebar, enable interactivity and use the **ngrok** url for _Request URL_ `_https://123123.ngrok.io/interactions`

![Interaction Callback](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-interaction-subscription.png)

Be sure to replace _https://123123.ngrok.io_ with the base url you got when ngrok was launched.

Commands (message like `/mycommand ...`) are different in **Slack** and requires a callback, to create a command click on _Slash commands_ on the sidebar and create a new command

![Slack Command](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-command.png)

Select the command (e.g. `mycommand` and use the **ngrok** url for _Request URL_ `_https://123123.ngrok.io/commands` (all commands will have the same _Request URL_). Be sure to replace _https://123123.ngrok.io_ with the base url you got when ngrok was launched.

`Slack Receiver` and `Slack Sender` have a double bot configuration for _development_ and _production_. By default is used the _development_ configuration. To use _production_ configuration, edit **Node-RED** settings file (_settings.js_) and set the _environment_ global variable to _"production"_. See [[here|Deploying-RedBot]] for more details.

**RedBot** also supports **Slack** events, in the chatbot use the [[Rules node|Rules-node]] to control the flow based on incoming events (the payload of the event will be in `msg.payload`) and use the [[Support table node|Support-table]] to see the list of supported events.