The `List Template node` is a template that allows you to present a set of items vertically.

It can be rendered in two different ways.
The first way renders the first item with a cover image with text overlaid. This is good to making the first item appear prominently above the other items.
The second way renders each item identically and is useful for presenting a list of items where no item is shown prominently.

Two or more `List Template node` can be chained to create a list to a maximum of four elements. Each template may have a maximum of one button.
To see a list of available buttons see the `Button node`.

The list may have a global button at the end of the list, to add the global button just chain a `List Template node` with an empty title, the buttons here will be used as global button for the list.

For each `List Template node` only the first button of the _buttons_ section will be shown. Every list item has also a _default action_ which acts like a `url` button. The first button of type `url` will be used as default action of the item (only the first button will be shown, if there's an additional `url` button in the _buttons_ list it will be used as default action) 

![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
