The Navbar component wraps a bootstrap navbar (see [here](http://getbootstrap.com/components/#navbar) for details) into a component usable directly from within Servoy.

![Navbar](navbar/images/image01.png)

A Navbar is a simple navigation bar that offers

* an optional branding logo on the left (the Servoy logo in the example above)
* an optional branding text on the left ("Servoy Navbar" in the example above)
* two bars with any number of 
 * plain texts
 * single clickable menu entries
 * dropdown menus showing a menu (one level)
 * buttons
 * text fields (optionally as type aheads)

One of the two bars is aligned to the left, the other to the right. Either one or both can be set.

Each item in the bar is a [MenuItem](#menuitem-type) javascript object with a position ("LEFT" or "RIGHT") and a displayType (e.g. "BUTTON") that controls how the single entry is displayed. Depending on the displayType a MenuItem's properties can have component specific meaning (for example the text property is used as placeholder text for an input field).

Table of contents
* [Navbar properties](#navbar-properties)
 * [MenuItem type](#menuitem-type)
    * [Display type MenuItem](#display-type-menuitem)
    * [Display type Text](#display-type-text)
    * [Display type Button](#display-type-button)
    * [Display type Input](#display-type-input)
    * [Display type Inputgroup](#display-type-inputgroup)
 * [SubMenuItem type](#submenuitem-type)
* [Navbar events](#inputgroup-events)
* [Navbar API](#inputgroup-api)

# Navbar properties

The component has the following core properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| brandLogo | Media | | An optional media shown as branding logo in the upper left corner. |
| brandLogoStyleClass | String | null | Optional style class(es) that can be added to the brandLogo media.  |
| brandText | String | | An optional branding text shown in the upper left corner (after the optional brandLogo) |
| fixed | String | | Controls whether the toolbar is fixed to either top or bottom of the screen |
| inverse | Boolean | false | When `true`, the navbar will be shown inverted (usually white text on black bar) |
| markClickedItemActive | Boolean | false | When `true`, items of displayType MENU_ITEM will be shown as "active" when clicked |
| menuItems | [menuItem[]](#menuitem-type) | null | The array holding all menu items currently shown |
| readOnly | dataprovider | false | The readonly state of the component, default false. |
| styleClass | String | null | Additional style class(es) of the component |
| visible | Boolean | true | The visible property of the component, default true. |

## MenuItem type

### Display type MenuItem

### Display type Text

### Display type Button

### Display type Input

### Display type Inputgroup

## SubMenuItem type

# Navbar events

# Navbar API