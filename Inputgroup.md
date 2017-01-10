Inputgroups are input fields with text- or button add-ons grouped into one element such as this one:

![Inputgroup](inputgroup/images/image01.png)

Table of contents
- [Inputgroup properties](#inputgroup-properties)
- [Inputgroup events](#inputgroup-events)
- [Inputgroup API](#inputgroup-api)

# Inputgroup properties

The component has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| addOnButtons | AddOnButton[] | null | An array of buttons added either left or right of the field |
| addOns | AddOn[] | null | An array of text add-ons added either left or right of the field |
| dataProvider | dataprovider | null | The dataprovider for the text field |
| enabled | Boolean | true | The enable state of the component, default true.  |
| format | String| null | The field's format |
| inputType | String | text | The input type of the field ("text", "password" or "number") |
| playeholderText | String | null | The placeholder text of the text field |
| readOnly | dataprovider | false | The readonly state of the component, default false. |
| styleClass | String | null | Additional style class(es) of the component |
| tabSeq | Number | null | The element's tab sequence |
| visible | Boolean | true | The visible property of the component, default true. |

## AddOnButton type

AddOnButton is a component specific javascript type with the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| imageStyleClass | String | null | An optional style class to render an image before the button's text. Any glyhicon or font awesome icon can be used (e.g. "glyphicon glyphicon-search" or "fa fa-car") |
| name | String | null | The name of the button (that name is passed as second argument to any event handler fired from the button) |
| onAction | Function | event:JSEvent, btnName:String, btnText:String, btnIndex:Number | onAction method of the button. The method fired receives a JSEvent, the button name, the button text and the button index as arguments. |
| onDoubleClick | Function | event:JSEvent, btnName:String, btnText:String, btnIndex:Number | onDoubleClick method of the button. The method fired receives a JSEvent, the button name, the button text and the button index as arguments. |
| onRightClick | Function | event:JSEvent, btnName:String, btnText:String, btnIndex:Number | onRightClick method of the button. The method fired receives a JSEvent, the button name, the button text and the button index as arguments. |
| position | String | "RIGHT" | Controls whether the button is shown left ("LEFT") or right ("RIGHT") of the text field. Default is "RIGHT" |
| styleClass | String | "btn-default" | Optional styleClass for the button. Typically one of bootstraps button classes ("btn-default", "btn-primary", "btn-success", "btn-info", "btn-warning", "btn-danger", "btn-link"). Default is "btn-default" |
| text | String | null | The text of the button |

Here is an example with two buttons:

![Buttons](inputgroup/images/image02.png)

In developer these buttons are defined as shown in the following screenshot:

<img src="inputgroup/images/image03.png" width="400">

## AddOn type

AddOn is a component specific javascript type with the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| position | String | "RIGHT" | Controls whether the button is shown left ("LEFT") or right ("RIGHT") of the text field. Default is "RIGHT" |
| text | String | null | The text to show |

# Inputgroup events

| Event | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| onAction| event:JSEvent | | Method that is executed when the enter key is hit. |
| onDataChange | oldValue:String, newValue:String, event:JSEvent | Boolean | Method that is executed when the data in the component is successfully changed. |
| onFocusGained | event:JSEvent| | The method that is executed when the component gains focus. |
| onFocusLost | event:JSEvent | | The method that is executed when the component looses focus. |
| onRightClick | event:JSEvent | | The method that is executed when a right click occurs in the text field. |

# Inputgroup API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [addAddOn](#addAddOn) | addOn:[AddOn](#addon-type) | | Adds an add-on text to the component. |
| [addAddOnButton](#addAddOnButton) | addOnButton:[addOnButton](#addonbutton-type) | | Adds an add-on button to the component. |
| [clearAddOnButtons](#clearAddOnButtons) | | | Removes all buttons from the component. |
| [clearAddOns](#clearAddOns) | | | Removes all add-on texts from the component. |
| [setAddOns](#setAddOns) | addOns:[AddOn[]](#addon-type) | | Sets all add-on texts of the component. |
| [setAddOnButtons](#setAddOnButtons) | addOnButtons:[addOnButton[]](#addonbutton-type) | | Sets all add-on buttons of the component. |
| [requestFocus](#requestFocus) | | | Requests the focus of the text field. |

## addAddOn

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| [AddOn](#addon-type) | addOnToAdd | The [AddOn](#addon-type) to add | Required |

**Returns** void

Adds the given [AddOn](#addon-type) to the component.

## addAddOnButton

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| [AddOnButton](#addonbutton-type) | addOnButtonToAdd | The [AddOnButton](#addonbutton-type) to add | Required |

**Returns** void

Adds the given [AddOnButton](#addonbutton-type) to the component.

## clearAddOnButtons

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |

**Returns** void

Removes all add-on buttons from the component.

## clearAddOns

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |

**Returns** void

Removes all add-on texts from the component.

## setAddOns

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| [AddOn[]](#addon-type) | addOns | The add-on texts to set | Required |

**Returns** void

Sets all add-on texts of the component.

## setAddOnButtons

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| [AddOnButton[]](#addonbutton-type) | addOnButtons | The add-on buttons to set | Required |

**Returns** void

Sets all add-on buttons of the component.

## requestFocus

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |

**Returns** void

Requests the focus of the component.