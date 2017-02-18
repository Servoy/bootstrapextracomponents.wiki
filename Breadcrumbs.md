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
| breadcrumbs | [crumb[]](#crumb-type) | null | An array of text add-ons added either left or right of the field |
| styleClass | dataprovider | null | The dataprovider for the text field |
| crumbStyleClass | Boolean | true | The enable state of the component, default true.  |
| lastCrumbStyleClass | String| null | The field's format |
| visible | Boolean | true | The visible property of the component, default true. |