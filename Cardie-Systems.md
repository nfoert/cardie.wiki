This page describes how some of the built in internal systems of Cardie work and how to use them when you're contributing.

# Card
This is an html template so you can create a Card element anywhere. It's created in `card.html` and controlled by `card.js`.

Create a card element by using the following in your html page.
```html
{% include "card.html" %}
```

Additionally, include the `card.js` file so it can be used.
```html
<script src="{% static '/main/scripts/global/card.js' %}"></script>
```

## Controlling the Card
Now that you've created the card the following JavaScript functions can be used on the card from `card.js`
All of these functions contain a `card_selector` attribute. This is the CSS selector used to find the card you want to use the function on.

### `card_delete_items`
This function removes all of the text and link items on the card. This is used when re-rendering the card, for example.

```js
card_delete_items(card_selector)
```

### `card_create_text_item`
This function creates a text item on the card with selector `card_selector`. It takes a `uuid` which is the ID for that item on the card, an `icon` which is the code for a [Phosphor Icon](https://phosphoricons.com) to be used in the item, and `text` is the text to be displayed after the icon on the card.

```js
card_create_text_item(card_selector, uuid, icon, text)
```

### `card_create_link_item`
This function creates a link item on the card with selector `card_selector`. It takes a `uuid` which is the ID for that item on the card, an `icon` which is the code for a [Phosphor Icon](https://phosphoricons.com) to be used in the item, `text` is the text to be displayed after the icon on the card, and a `url` which is the url the user should be taken to when the link is clicked.

```js
card_create_link_item(card_selector, uuid, icon, text, url)
```

### `card_render_from_json`
This function renders a card at the selector `card_selector` with the provided `json` to create a full card. This is used for example, when fetching the json of a card from the server.

```js
card_render_from_json(card_selector, json)
```