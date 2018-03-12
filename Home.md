Welcome to the formgen-react wiki!

## Main functionality
If you need a form that should render UI Fabric controls within an responsive layout that should validate and should be translatabel then you are with formgen-react right. 

To add a form at your project, simple install formgen-react and import the Form.
Also create an JSON or an JSON File that define the structure of your form

### Form Declaration

```ts
import * as React from 'react';
import Form from 'formgen-react';
var jsonForm = require('./test.json');

export class Example extends React.Component {
render() {
  return (<Form jsonFormData={jsonForm}  />)
  }
}
```
### Configuration with JSON

```JSON
{
    "$schema": "../schemas/jfrom-schema.json",
    "id": "testform",
    "title": "Test Form",
    "rows": [{
        "columns": [{
                "controls": [{
                    "id": "info",
                    "title": "<b>This is a Info about this Test Document in Englisch</b>",
                    "control_type": [ "InfoText" ]
                },{
                    "id": "text",
                    "title": "Textbox",
                    "control_type": [ "Textbox" ],
                    "info": "Info Test",
                    "label_position": [ "Left"]
                },{
                    "id": "submit",
                    "control_type": ["SubmitButton"]
                }
            ]
        }]
    }]
 }
```

now when you start you project you should get a result as follow:
![](https://user-images.githubusercontent.com/37234511/37279413-06ba8474-25eb-11e8-8c21-7e31e11f9882.GIF)

The "$schema" tag is optional. Only need when you want have intelisense support on your json Editor. To make this work you need to download the following 3 schemas and store it in an "schemas" folder:

[Form Schema](../blob/master/src/schemas/jfrom-schema.json)<br/>
[Translation](../blob/master/src/schemas/translation-schema.json)<br/>
[Object Translation](../blob/master/src/schemas/objecttranslation-schema.json)<br/>

A more complex form definition you can finde at [Test Form](../blob/master/src/samples/test.json)<br/>