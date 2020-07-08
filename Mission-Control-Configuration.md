Configuration of **Mission Control** is inside **Node-RED**'s configuration file _settings.js_ (generally located at _~/.node-red/settings.js_.

```javascript
{
  // ...
  missionControl: {
    dbPath: '/Users/my-user/mission-control',
    pluginsPath: '/Users/my-user/mission-control/dist-plugins',
  }
}
```


| Name        | Type   | Required | Description                                                  |
|-------------|--------|----------|--------------------------------------------------------------|
| dbPath      | string | yes      | The folder used to store the mission-control.sqlite file. Just the folder. If file doesn't exist it will created a blank one. |
| pluginsPath | string | yes      | The folder used to store the external plugins                |
| host        | string | yes      | The host address (IP or domain). It's used to receive GraphQL subscriptions on the client. If not specified it's defaulted to _localhost_ |
| salt        | string | no       | Salt used to encrypt admin password. It's reccomended to pick up a random a unique value here |
| root        | string | no       | URL of Mission Control. Defaults to _/mc_                    |
