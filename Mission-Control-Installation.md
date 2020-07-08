**Work in progress**

Install **Node-RED** *(skip if already installed)*

```
sudo npm install -g node-red
```

Install **RedBot** *(skip is already installed)*

```
cd ~/.node-red
$ npm install node-red-contrib-chatbot
```

Install **Mission Control**

```
cd ~/.node-red
$ npm install node-red-contrib-chatbot-mission-control
```

Now point the browser to the **Mission Control** url

```
http://localhost:1880/mc
```

And user *admin* / *admin* as username and password.

After installation:

1. Change the password of the *admin* user

2. Edit the configuration of **Node-RED**'s _settings.js_  and set a path for the database and downloaded plugins

```
{
  // ...
  missionControl: {
    dbPath: '/Users/my_user/mc',
    pluginsPath: '/Users/my_user/mc/dist_plugins'
}
```

By default **Mission Control** uses the package directory to store the database and downloaded plugins, this is good for testing but in production is very dangerous: every time a new version or **RedBot** / **Mission Control** is installed the database is overwritten and the downloaded plugins deleted.

Pay attention to remove the keys `httpNodeAuth` and `httpStaticAuth`from the _settings.js_ of **Node-RED**, otherwise this static authentication will interfere with the **Mission Control**'s one.