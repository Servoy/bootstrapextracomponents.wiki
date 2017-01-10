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

## MenuItem type

### Display type MenuItem

### Display type Text

### Display type Button

### Display type Input

### Display type Inputgroup

# Navbar events

# Navbar API