The `Messenger Template node` is used to send any of the supported template in Facebook Messenger:

* [Generic template](https://developers.facebook.com/docs/messenger-platform/send-messages/template/generic)
* [Button template](https://developers.facebook.com/docs/messenger-platform/send-messages/template/list)
* [Media template](https://developers.facebook.com/docs/messenger-platform/send-messages/template/media)
* [Product template](https://developers.facebook.com/docs/messenger-platform/send-messages/template/product)
* [Receipt template](https://developers.facebook.com/docs/messenger-platform/send-messages/template/receipt)
* [Customer Feedback Template](https://developers.facebook.com/docs/messenger-platform/send-messages/templates/customer-feedback-template) 

For the last two templates it's not available an advanced UI, just a JSON editor where to copy and paste the payload for the desired template (read the **Facebook** documentation about how to generate it).

Two _generic templates_ can be combined together in a carousel by simply chaining `Messenger Template node` (to maximum of 10). Each template can have a maximum of 3 buttons, `title` and `subtitle` are limited to 80 chars.

_Generic templates_ and _button template_ can have up to 3 buttons, see `Buttons node` for a complete list of available buttons (only `quick-reply` and `location` are not available here). 

In order to create a generic template in a upstream `Function node`
```
msg.payload = {
  templateType: 'generic',
  title: 'my title',
  subtitle: 'I am a sub title',
  imageUrl: 'http://image.server.com/cover.png',
  buttons: [
    {
      type: 'url',
      url: 'http://javascript-jedi.com',
      label: 'Javascript Jedi'
    }
  ]
}
```
or in order to pass a collection of elements for the carousel
```
msg.payload = {
  elements: [
    {
      templateType: 'generic',
      title: 'my title',
      subtitle: 'I am a sub title',
      imageUrl: 'http://image.server.com/cover.png',
      buttons: [
        {
          type: 'url',
          url: 'http://javascript-jedi.com',
          label: 'Javascript Jedi'
        }
      ]
    },
    {
      templateType: 'generic',
      title: 'another title',
      subtitle: 'Second sub title',
      imageUrl: 'http://image.server.com/cover2.png',
      buttons: [
        {
          type: 'url',
          url: 'http://javascript-jedi.com',
          label: 'Javascript Jedi'
        }
      ]
    }
  ]      
}
```
Some additional parameters can like _shareable_ or _aspectRatio_ can be defined using the `Params node`.

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| title | string | Title of the list element |
| subtitle | string| Sub title of the list element |
| imageUrl | string | Url of the image element |
| buttons | array of [button]| Array of buttons, see `Buttons node` for more details |
| sharable | boolean| The list can be shared |
| aspectRatio | string | Aspect ratio of the image. Valid values: _horizontal_, _square_ |
| elements | array of [element] | An array of elements for the carousel (here are the elements created by the previous chained `Generic Template node` |

The `[element]` object

| Name | Type |Description |
| --- | --- | --- |
| title | string | Title of the generic template element |
| subtitle | string| Sub title of the generic template element |
| imageUrl | string | Url of the generic template image |
| buttons | array of [button]| Array of buttons, see `Buttons node` for more details |

![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)

