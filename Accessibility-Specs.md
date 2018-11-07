## Headings
* Headings exist to convey semantic meaning, and should not be used merely to provide visual styling
* h1 = Heading
* h2 = Sub-heading
* h3 = Sub-sub-heading

### Acceptable Heading Progressions
* h1 -> h2
* h2 -> h2
* h2 -> h3
* h3 -> h2
* h3 -> h3

### Unacceptable Heading Progressions
* h1 -> h3    This is always bad HTML
* h2 -> h1    This may be acceptable in some circumstances, but not for our theme
* h3 -> h1    This may be acceptable in some circumstances, but not for our theme

## Links and Buttons
* Like headings, these convey semantic meaning, and the appropriate element should be chosen so as to convey the right meaning
* Appearance can be modified to fit the style guide by using CSS
* For example, the call to "Get Started" at the top of each page in the theme is styled to look like a button, but it is actually a hyperlink. So the correct tag to use here is `<a>` and not `<button>` or `<input>`
* Where buttons are used, please add a type attribute to indicate what the button does
* Use `type="button"` when the button is being used to make something happen on the page (e.g. to display more content)
* Use `type="submit"` when the button is being used to submit a form
* Use `type="reset"` when the button is being used to reset a form

## Menus
* No nested menus on mobile
* All sub-menu items on mobile are included in the list of menu items under their respective top-level menu item
* On desktop, top-level menu items with sub-menus are indicated by a down arrow
* Tabbing to a top-level menu item with a sub-menu will cause that sub-menu to open automatically, so that hitting tab again will move the cursor into the sub-menu
* Tabbing to the next top-level menu item will cause the previous sub-menu to close

## Focus
* When text is in focus, browsers indicate this automatically by using a dotted outline. This should not be removed by any code
* If it is necessary to add an outline to specific elements (such as the logo), the CSS is:
    - `outline: 1px dotted #fff;`
* When other items are in focus, a dotted outline might not not be visible. In such cases, another means must be used to highlight focus
* On menu items, focus is indicated by a change in both font and background colors:
    - `color: rgb(4, 4, 2);`
    - `background: #fff;`
* On other items (such as those styled to look like buttons), use the following CSS:
    - `box-shadow: 0px 0px 6px 4px #fff;`
