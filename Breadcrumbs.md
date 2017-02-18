The Breadcrumbs components wraps the standard [Bootstrap breadcrumbs](http://getbootstrap.com/components/#breadcrumbs) used to display navigational hierarchy in a simple NG client component. Here is how the component looks like

![Breadcrumbs](breadcrumbs/images/image_01.png)

Table of contents
* [Breadcrumbs properties](#breadcrumbs-properties)
 * [Crumb type](#crumb-type)
* [Breadcrumbs events](#breadcrumbs-events)
* [Breadcrumbs API](#breadcrumbs-api)

# Breadcrumbs properties

The component has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| autoRemoveWhenClicked | Boolean | true | When true, all crumbs to the one that was clicked will be removed on click |
| breadcrumbs | [crumb[]](#crumb-type) | null | An array of all crumbs |
| styleClass | String | null | Additional style class(es) of the component |
| crumbStyleClass | String | null | The style class used for crumbs  |
| lastCrumbStyleClass | String | null | The style class used for the last crumb |
| visible | Boolean | true | The visible property of the component, default true. |

## Crumb type

Crumb is a component specific javascript type with the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| crumbId | String | null | An Id used to identify the crumb |
| displayName | String | null | The name of the crumb as shown in the component |

# Breadcrumbs events

| Event | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| onCrumbClicked | event:JSEvent, crumb:[crumb](#crumb-type), index:Number | | Fired when a crumb is clicked |

# Breadcrumbs API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [addCrumb](#addCrumb) | crumb:[crumb](#crumb-type) | | Adds the given crumb to the end of the list of crumbs. |
| [removeLastCrumb](#removeLastCrumb) | | | Removes the last crumb from the component. |
| [setCrumbs](#setCrumbs) | crumbs:[crumb[]](#crumb-type) | | Sets all crumbs of the component. |
| [removeCrumbsAfter](#removeCrumbsAfter) | index:Number | | Removes all crumbs after the given index. |

## addCrumb

Adds a [crumb](#crumb-type) at the end

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| [crumb](#crumb-type) | crumb | The [crumb](#crumb-type) to add | Required |

**Returns** void

## removeLastCrumb

Removes the last crumb

**Params** none

**Returns** void

## setCrumbs

Sets all crumbs

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| [crumb[]](#crumb-type) | crumbs | The [crumbs](#crumb-type) to set | Required |

**Returns** void

## removeCrumbsAfter

Removes all crumbs after the given index

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| Number | index | The index after which all crumbs are removed | Required |

**Returns** void