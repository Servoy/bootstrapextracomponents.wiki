The Slider component offers simple or range sliders.

## Table of contents
* [Slider examples](#slider-examples)
* [Developer properties view](#slider-properties-view)
* [Slider properties](#slider-properties)
* [Custom types](#custom-types)
* [Gradient type](#slider-type)
* [Slider events](#slider-events)
* [Slider API](#slider-api)
* [Custom styling](#custom-styling)

# Slider examples

# Developer properties view

# Slider properties

The component has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| autoHideLimitLabels | Boolean | true | Set to false to disable the auto-hiding behavior of the limit labels |
| ceil | Number | dataProvider value | Maximum value for a slider |
| dataChangeOnSlideEnd | Boolean | true | Set this to false to update the dataProvider(s) while the user drags the slider and not only when the user is done dragging |
| dataProvider | dataProvider | null | The dataProvider for the slider value (or the minimum value when using a range slider) |
| dataProviderHigh | dataProvider | null | The dataProvider for a range slider's maximum value |
| draggableRange | Boolean | false | When set to true and using a range slider, the range can be dragged by the selection bar. Applies to range slider only. |
| draggableRangeOnly | Boolean | false | Same as draggableRange but the slider range can't be changed. Applies to range slider only. |
| enabled | Boolean | true | Set to false to disable the slider. |
| floor | Number | 0 | Minimum value for a slider |
| formattingFunction | String | null | Can be given a function code as string that can be used to format numbers client side. The formatting function receives the value to be formatted and the type of value it gets. As value types it can receive one of 'value', 'high' (the high label), 'floor' (the floor label), 'ceil' (the ceil label) or 'tick-value'. It can return any string that will be used to display the given value. |
| getDataProviderID | Boolean | true | xxx |
| getDesignTimeProperty | Boolean | true | xxx |
| getElementType | Boolean | true | xxx |
| getHeight | Boolean | true | xxx |
| getLabelForElementName | Boolean | true | xxx |
| getLabelForElementNames | Boolean | true | xxx |
| getLocationX | Boolean | true | xxx |
| getLocationY | Boolean | true | xxx |
| getName | Boolean | true | xxx |
| getValueListName | Boolean | true | xxx |
| getWidth | Boolean | true | xxx |
| hideLimitLabels | Boolean | true | xxx |
| hidePointerLabels | Boolean | true | xxx |
| location | Boolean | true | xxx |
| logScale | Boolean | true | xxx |
| maxLimit | Boolean | true | xxx |
| maxRange | Boolean | true | xxx |
| minLimit | Boolean | true | xxx |
| minRange | Boolean | true | xxx |
| noSwitching | Boolean | true | xxx |
| numberFormat | Boolean | true | xxx |
| precision | Boolean | true | xxx |
| pushRange | Boolean | true | xxx |
| putClientProperty | Boolean | true | xxx |
| selectionBarColorFunction | Boolean | true | xxx |
| selectionBarGradient | Boolean | true | xxx |
| showOuterSelectionBars | Boolean | true | xxx |
| showSelectionBar | Boolean | true | xxx |
| showSelectionBarEnd | Boolean | true | xxx |
| showTicks | Boolean | true | xxx |
| showTicksValues | Boolean | true | xxx |
| size | Boolean | true | xxx |
| step | Boolean | true | xxx |
| stepsArray | Boolean | true | xxx |
| styleClass | Boolean | true | xxx |
| tickColorFunction | Boolean | true | xxx |
| ticksArray | Boolean | true | xxx |
| ticksInterval | Boolean | true | xxx |
| ticksValuesInterval | Boolean | true | xxx |
| vertical | Boolean | true | xxx |
| visible | Boolean | true | xxx |

# Custom types

## Gradient type

# Slider events

# Slider API

# Custom styling