The plugin index file is the right place to register additional functionalities in pre-determined regions of the application

## Devices

### Add header in device page

To add an header in the general information of the device detail page

```javascript
plug(
  'device-header',
  ({ device }) => {
    return <span>{device.payload.network.apn.name}</span>
  },
  {
    label: 'A label',
    edit: '/network/my_config',
    id: 'my-id',
    tooltip: 'Edit this param'
  }
);
```

The available options

| Option  | Required | Type   | Description                                                  |
|---------|----------|--------|--------------------------------------------------------------|
| id      | yes      | string | The device id                                                |
| label   | yes      | string | A descriptive label                                          |
| tooltip | no       | string | Tooltip text for the edit button                             |
| edit    | no       | string | The path of the portion of json schema to edit (i.e. _/network/my_config_ |

And example of React view

```javascript
({ device }) => {
 	return <span>{device.payload.my_param}</span>
 }
```


The React view receives the following properties from the device detail view

| Property | Type   | Description     |
|----------|--------|-----------------|
| device   | device | A device object |


## Content Management System 
### Adding a tab to the content modal
The code below will add a tab to the content modal

```javascript
import { plug } from 'code-plug';

plug('content-tabs', MyTab, {
  id: 'content-configuration',
  label: 'Configuration',
  defaultVisible: true
});
```

The available options

| Option     | Required | Type            | Description                                                  |
|------------|----------|-----------------|--------------------------------------------------------------|
| id         | yes      | string          | The unique id of the tab                                     |
| label      | yes      | string          | The tab label                                                |
| namespace  | no       | string/[string] | List of content namespaces for which the table is visible. Empty array or null means it's always visible |
| permission | no       | [string]        | In order to show the tab, user must have one of these permissions |

An example of custom tab

```javascript
const MyTab = ({ formValue = {}, onChange = () => {}, disabled = false }) => (
  <div className="my-tab">
    <input 
      value={formValue.my_field}
      onChange={e => onChange({ ...formValue, my_field: e.target.value }}
	  />
  </div>
);
```

It's important to remember that a tab is only able to change the `payload` key of the content, which is space where all custom plugins store the extension to the contents, it's important to preserve the content of payload without overwriting other plugin's extension.

The React view receives the following properties by the modal view

| Property  | Type     | Description                                                  |
|-----------|----------|--------------------------------------------------------------|
| formValue | object   | The hash of the  `payload` field of the current content      |
| onChange  | function | Propagate the change, always send all the payload value with `onChange({ ...formValue, my_field: ... })` otherwise other's plugin value will be overwritten |
| disabled  | boolean  | Disable the form (for example while saving)                  |
