To create a **Microsoft Teams** chatbot first install the **App Studio** application in the application store, then open the app and switch to the tab _"Manifest editor"_ then _"Create a new app"_.  

You will need to fill all required fiels to create the application manifest, but before doing that, create your inbound link. **Microsoft Teams** requires a public link to send the incoming messages to, we'll use **[ngrok](https://ngrok.com/)** to create a https tunnel for our local **Node-RED** instance. Install it, then open a shell window and run

```
ngrok http 127.0.0.1:1880
```
You should get something like

![ngrok](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/facebook-1.png)

Grab the https address you get, something like https://123123.ngrok.io, this is the base url that points back to your **Node-RED** instance.

The callback is

```
http://youraddress.ngrok.io/redbot/msteams
```
Now let's get back to the manifest page and fill in all the required fields in the section _"App details"_, click on the _"Generate"_ button to create an _appId_ (it will be used in the bot configuration in **RedBot**).
Then switch to the tab _"Bots"_ and click on _"Set up"_ (this will add the chatbot functionality to the application): select "My Bot supports uploading and downloading file" and all scopes (_"Personal"_, _"Team"_, _"Group Chat"_), then click on _"Create Bot"_.

![Create Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/msteams-1.png)

Now grab the bot _appId_ just below the name of the chatbot (note that is not the same _appId_ of the manifest file).
In the messaging point set the **ngrok** callback you have create before (be sure to hit _"Enter"_ and that a small green validation mark appears) 

![Application Id](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/msteams-2.png)

Click on _"Generate new password"_ to create an _Application password_, store this password somewhere, it will displayed just once.

Now switch to _"Test and distribute"_ section and click _"Download"_ to get the manifest package. Now go back to the application store and click on _"Upload a custom app"_ and select the previously downloaded manifest file.

![Upload Manifest](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/msteams-3.png)

Pay attention here: when the callback url will change (for example you've restarted **ngrok**), you will need to edit the manifest file in the **App studio** then update the _"Messaging endpoint"_ and bumping the app version, then download again the manifest file and upload it again in the _"Built for ..."_ link in the application store.

Now create open the `MSTeam receiver node` and create a configuration and fill in the _appId_ and _Application password_ you got before. 


 
