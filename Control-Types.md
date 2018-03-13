## Control Types and enhancing it
There are many contrls build in the module. If you need some other, then you can add your own control and used it togehter with the OOB Controls. Therefore see:<br>
[Custom Enhancements](./Custom-Enhancements.md)<br/>

| JSON Enum  | Description | Implemented Control | Comment |
| ------------- | ------------- | ------------- |------------- |
| DropDown |    |   |   |
| CascadingDropDown |   |   |   |
| ComboBox |   |   |   |
| ChoiceGroup |   |   |   |
| Checkbox |   |   |   |
| Textbox | Textbox | <a href="https://developer.microsoft.com/en-us/fabric#/components/textfield">UI Fabric TextField</a> | Can also be used for Number Input and validate it. See [Validation](./Validators.md)  |
| RichtTex |   |   |   |
| MaskedTextbox |   |   |   |
| DatePicker |   |   |   |
| Time |   |   |   |
| InfoText |   |   |   |
| Rating |   |   |   |
| Slider |   |   |   |
| SpinButton |   |   |   |
| Toggle |   |   |   |
| TabContainer |   |   |   |
| Tab |   |   |   |
| SubmitButton |   |   |   |
| CancelButton |   |   |   |
| CustomButton |   |   |   |
| PeoplePicker |   |   |   |
| DateTimePicker |   |   |   |
| TimePicker |   |   |   |
| Custom  | See [Custom Enhancements](./Custom-Enhancements.md) |   |   |

## Configuration from the Controls
Basicaly you can use in the JSON node for a control the JSON object "config". The most of the properties that are available at the props for the origin control (See column "Used Control") can be used here to configure the control. 

Here a list of the properties that cannot be overwriten in the config:

| Control  | Properties |
| ------------- | ------------- |
| DropDown |    |
| CascadingDropDown |   |
| ComboBox |   |
| ChoiceGroup |   |
| Checkbox |   |
| Textbox |   |
| RichtTex |   |
| MaskedTextbox |   |
| DatePicker |   |
| Time |   |
| InfoText |   |
| Rating |   |
| Slider |   |
| SpinButton |   |
| Toggle |   |
| TabContainer |   |
| Tab |   |
| SubmitButton |   |
| CancelButton |   |
| CustomButton |   |
| PeoplePicker |   |
| DateTimePicker |   |
| TimePicker |   |

### Example
If you want to an placeholder in the Texbox then see the documentation for it (<a href="https://developer.microsoft.com/en-us/fabric#/components/textfield">TextField</a>) go to the example with placholder at "TextField with Placeholder" there you finde that you can use "placeholder" as property. so you JSON look like:
```JSON
"controls": [{
    "id": "text",
    "title": "Textbox",
    "control_type": [ "Textbox" ],
    "config": {
        "placeholder": "This is my placeholder Text"
    },
    "config_trans": {
        "properties": [{
            "key": "placeholder",
            "object_trans": {
                "de": "Placeholder DE",
                "fr": "Placeholder FR",
                "it": "Placeholder IT"
            }
        }]					
    }    
}]
```
### Databinding and Events
You cannot catch events here or binding data. See:<br/>
Events: [Even handling](./Event-handling.md)<br/>
Databinding: [Databinding](./Databinding.md)

### Translation
If you need to translate some confi properties you can use the "config_trans" to do that. More Info see [Translations](./Translation-Localization)