The plugin index file is the right place to register additional functionalities in pre-determined regions of the application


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
