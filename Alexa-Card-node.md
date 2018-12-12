Cards are shown in graphical enabled devices and in the timelines of Alexa app.

In order to add a card to a speech output, just chain the nodes

![Example Alexa Card](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-alexa-card-png)

In order to create a card programmatically in a upstream `Function node`:

```javascript
msg.payload = {
  cardType: 'standard',
  title: 'Title of the card',
  text: 'Some descriptive text here',
  smallImage: 'https://placeimg.com/320/240/any',
  largeImage: 'https://placeimg.com/640/480/any'
};
```

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| cardType | string | Type of card. One of: _simple_, _standard_, _linkAccount_, _askForPermissionsConsent_ |
| title | string | The title of the card |
| content | string | Text of the card _simple_ |
| text | string | Content of the card _standard_ |
| smallImage | string | URL of image (small). Only for _standard_ type |
| largeImage | string | URL of image (large). Only for _standard_ type |


![Alexa](https://img.shields.io/badge/platform-Alexa-blue.svg?colorB=23cbfd)