## Index Pages

Follow these general patterns for index pages:

* Breadcrumbs at the top with folder style slashes between each level and design to match the theme of the website.
* Filter section collapsed by default with search / reset buttons on bottom left when expanded (see [OSCaR for example](https://drive.google.com/open?id=0B1cwpjAA4a0SSTR0ZlBvY2llZm8)).
* Add new item button on bottom right and floating on the screen and always visible (see [Wikiupedua for example](https://drive.google.com/open?id=0B1cwpjAA4a0STFFQVmE5TlNBY1k)).
* Table layout is the default
* Table is sortable
* Button to switch between table and card layout
* Use [masonry](https://masonry.desandro.com/) for dynamically resizing cards if necessary.
* For card layout then follow the [card layout pattern](https://getbootstrap.com/docs/4.0/components/card/).
* In card layout always follows same pattern of title at top with 3 buttons at the bottom: HISTORY, EDIT, DELETE (see [Wikiupedia for example](https://drive.google.com/open?id=0B1cwpjAA4a0SOUltYnVIZXdvUVk))
* Use the same font and color on the header

## Show Pages

Follow these general patterns for show pages:

* Breadcrumbs at top
* Header bar at top just under (see [Wikiupedia for example](https://drive.google.com/open?id=0B1cwpjAA4a0SZlVVaGVtbHlaMzA))
* Images displayed as cards running left to right across the top
* Type / Value details displayed as list separated by dots (see [Yellow Page for example](https://drive.google.com/open?id=0B1cwpjAA4a0SNW94YTlxa1NxblU))
* If item has children show a button that will link to the children index view for that item (see [Wikiupedia for example](https://drive.google.com/open?id=0B1cwpjAA4a0SWFdkSnV0TUhqbTQ))
* Show the 3 buttons at the bottom: HISTORY, EDIT, DELETE similar to card view (see [Wikiupedia for example](https://drive.google.com/open?id=0B1cwpjAA4a0SdllfWEk0R2Roa2M))

## Form Pages

Follow these general patterns for form pages:

* Put field name above the form element
* Put a star symbol next to fields that are required
* Show a "Save" OR "Update" button in the bottom left with a "Cancel" button next to it,.
* Multi-select drop downs should appear like a standard 'Select2' component.
* Rich text boxs should only show buttons for Bold, Italic, Justification and Lists.
* For sub-resource lists then wrap in a box and put a plus in the top right of the header of the box and have a a delete and an optional move / re-order button next to each item (see [Wikiupedia for example](https://drive.google.com/open?id=0B1cwpjAA4a0SRkluT0lZSFFOWVU))