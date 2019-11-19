To create Microsoft Teams a chatbot first install the App Studio application in the application store, then open the app and switch to the tab "Manifest editor" then "Create a new app".  

You will need to fill all required fiels to create the application manifest, but before doing that, create your inbound link. Microsoft Teams requires a public link to send the incoming messages to, we'll use **ngrok** to create a https tunnel for our local **Node-RED** instance. Install it, then open a shell window and run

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
Now let's get back to the manifest page and fill in all the required fields in the section "App details", click on the Generate button to create an appId (it will be used in the bot configuration in RedBot).
Then switch to the tab "Bots" and click on "Set up" (this will add the chatbot functionality to the application): select all checkboxes in the "Messaging bot" section and scope "Personal", then click on "Create Bot".

image1

Now grab the autorizationToken just below the name of the chatbot and in the messaging point set the ngrok callback you have create before.

image2

Now switch to "Test and distribute" section and click "Download" to get the manifest package. Now go back to the application store and click on "Upload a custom app" and selecte the previously downloaded manifest file.

image 3

Pay attention here: when the callback url will change (for example you've restarted ngrok), you will need to edit the manifest file in the **App studio** then update the "Messaging endpoint" and bumping the app version, then download again the manifest file and upload it again in the "Built for ..." link in the application store.


 
