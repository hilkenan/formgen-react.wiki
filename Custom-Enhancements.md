## Custom Control
If you want to add additional controls without to contribute the module itself.
E.g. if you has to implement special controsl for a customer, then you can to
this. You can then also combine those custom controls with standard module
controls. Here the steps and examples how to do this:

-   Create a Control that inherit from
    [FormBaseInput](../blob/master/src/formBaseInput/FormBaseInput.ts). You can
    use 3 generic tyes:

    -   Property Interface from the Inner control (if more than one then create
        a new one that combine all together). The “config” attribute can then be
        set those properties. “any” if no interface is available for properties.
        this.ConfigProperties is the object that will hold the settings coming
        from the JSON (attribute “config”)

    -   Property Interface for the control itself. (props). If you want use your
        own, then this interface has to inherit from IFormBaseInputProps

    -   State interface for the control. If you want implement your own, then
        this has to inherit from IFormBaseInputState.

-   For proper Label and Info rendering you should implement your control inside
    of an “InnerControl” component. This make sure that label and Info Icon is
    set correctly. If you want implement this by your own, then it is your
    responsibility that Label is set.

-   Create new array of DynamicControl. Add a new object:

    -   typeName: Any unique identifying string in the form. This string you can
        use then as control_type for in the JSON “control” object. Important: Do
        not use the type name of an standard control. This is unsupported.

    -   controlType: The type of your Control:

-   Set this array as parameter to the Form components customControls property.

-   Use the typeName on any control in your JSON definition as “control_type”

-   Now your control will rendered at this place

### Example

Definition for the customControls (here are two controls implemented):
```ts
const customControls:DynamicControl[] = [
 { typeName: "MyCustomControl1", controlType: CustomControl1 },
 { typeName: "MyCustomControl2", controlType: CustomControl2 },
];
```

Form Definition to set the customControl:
```tsx
ReactDOM.render(
 <Form 
 customControls={ customControls }
 jsonFormData={jsonForm} />,
 document.getElementById('form') as HTMLElement
);
```
JSON Definition for thos two controls:
```JSON
{
    "id": "testform",
    "title": "Test",
    "rows": [{
        "columns": [{
            "controls": [{
                "id": "Test1",
                "title": "Test Control 1",
                "control_type": [ "MyCustomControl1" ]
            },{
                "id": "Test2",
                "title": "Test Control 2",
                "control_type": [ "MyCustomControl2" ]
            },{
                "id": "submit",
                "control_type": ["SubmitButton"]
            }]
        }]
    }]
}
```

## Custom Validators
If you want to use a custom validation on any control (all controls support custom validation). Then follows this steps:
- Create a object that implements the interface IValidator (takes a value parameter and return a string that will be show as error message. If blank is returned then its valid)
-   Create new array of CustomValidator. Add a new object:
    -   typeName: Any unique identifying string in the form. This string you can use then as validator_type in the JSON “validator” object. Important: Do
        not use the type name of an standard validator. This is unsupported.
    -   validatorType: The type of your Validator
-   Set this array as parameter to the Form components customValidators property.
-   Use the typeName on any validator in your JSON definition as “validator_type”

-   Now your validator will validate the control where it is defined.

### Example
Definition for the customValidators (here are two validators implemented):
```ts
const customValidators:CustomValidator[] = [
 { typeName: "MyValidator1", validatorType: CustomValidator1 },
 { typeName: "MyValidator2", validatorType: CustomValidator2 },
];
```
Form Definition to set the customControl:
```tsx
ReactDOM.render(
 <Form 
 customValidators={ customValidators }
 jsonFormData={jsonForm} />,
 document.getElementById('form') as HTMLElement
);
```
JSON Definition for thos two validators:
```JSON
{
    "id": "testform",
    "title": "Test",
    "rows": [{
        "columns": [{
            "controls": [{
                "id": "Test1",
                "title": "Test Control 1",
                "control_type": [ "Textbox" ],
                "validators": [{
                    "validator_type": [ "MyValidator1" ]
                },{
                    "validator_type": [ "MyValidator2" ]
                }]
            }]
        }]
    }]
}
```

