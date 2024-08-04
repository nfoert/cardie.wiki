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

# Background Blur
This system is used to show a background blur when a dialog or something similar is opened.

## Controlling the background blur
First, import the required JavaScript file to your html page
```html
<script src="{% static '/main/scripts/global/background_blur.js' %}"></script>
```
Then you can run the below functions on your page.

### `show_background_blur`
Shows the background blur with a nice animation

```js
show_background_blur()
```

### `hide_background_blur`
Hides the background blur with a nice animation

```js
hide_background_blur()
```

# Favicon
This is a system used to change the favicon between the light and dark icons depending on the color theme of the browser/system.

## Importing the favicon system
To use this system on your page, you should first define the fallback favicon in your `<head>` element.

```html
<head>
    <link rel="shortcut icon" type="image/png" href="{% static '/main/images/favicon_light.ico' %}"/>
</head>
```

Then, you can add the JavaScript file to the page
```html
<script src="{% static '/main/scripts/global/favicon.js' %}"></script>
```

# Notifications
![image](https://github.com/user-attachments/assets/a0b098c6-1cff-4983-98f2-859227b3ff9a)

This system allows your code to send notifications to the user in case of an error or to show that a task has completed successfully.

## Usage
First, import the required JavaScript file:
```html
<script src="{% static '/main/scripts/global/notifications.js' %}"></script>
```
Now, you can run the function to create the notification.

### `create_notification`
This function takes a `header`, which is the header text of the notification, `body` which is the smaller body text for the notification, and `icon` which is the code for a [Phosphor Icon](https://phosphoricons.com) to be displayed on the notification.
```js
create_notification(header, body, icon)
```

# Logging
The logging system is an easy way to log information to the client-side console. The default `LOG_LEVEL` is set in `logging.js`.
Allowed log levels are `DEBUG`, `INFO`, `WARNING`, and `CRITICAL`.

### `log`
This function takes a `level` which is the log level for this specific message, and `text` which is the text to be shown on the log message.
```js
log(level, text)
```

# Dialog
The dialog system is a way to create dialog boxes in Cardie. It's basically just the [HTML dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) with some custom styling and animations.

## Creating a Dialog
You can create a dialog box like so:
```html
<dialog id="dialog_id" class="ui_dialog_generic">
    <div class="ui_dialog_generic_top">
        <p class="ui_text_subheader_left ui_dialog_generic_top_text">Dialog Title</p> <!-- Title of the Dialog -->
        <button class="ui_button_icon ui_dialog_generic_top_close"><i class="ph-bold ph-x-circle"></i></button> <!-- Close button for the dialog -->
    </div>

     <!-- The other intractable elements of the dialog go here-->
</dialog>
```

## Controlling the Dialog
To control the dialog you need to register two event listeners, one to open the dialog, and one to close it. We use `.showModal()` here because it places the dialog on top of any other contents of the page and makes the rest of the page not intractable. You can also use `.show()` instead.
```js
document.querySelector("#button_to_open_dialog").addEventListener("click", (event) => {
    document.querySelector("#dialog_id").showModal();
});
```
Here's the event listener to close the dialog.
```js
document.querySelector("#dialog_id > .ui_dialog_generic_top > .ui_dialog_generic_top_close").addEventListener("click", (event) => {
    document.querySelector("#dialog_id").close();
});
```

And now you have a fully functional dialog box! You can add more UI elements to make your dialog perform the function you need it to do.