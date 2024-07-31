This page describes how to use all of the UI elements defined in `ui.css`.

# Usage
To use the UI elements, import the two stylesheets like this:
```html
<link rel="stylesheet" type="text/css" href="{% static '/main/variables.css' %}">
<link rel="stylesheet" type="text/css" href="{% static '/main/ui.css' %}">
```

## Buttons
### `ui_button_large`
![image](https://github.com/user-attachments/assets/4dcce1ca-92fb-40b4-84d2-10324e4e808f)

```html
<button class="ui_button_large">Large Button <i class="ph-bold ph-arrow-circle-right"></i></button>
```

### `ui_button_grid`
![image](https://github.com/user-attachments/assets/bb5c1d26-1f6e-4686-b1f8-efb5169f9764)

```html
<button class="ui_button_grid">Grid Button <i class="ph-bold ph-arrow-fat-line-down"></i></button>
```

### `ui_button_icon`
![image](https://github.com/user-attachments/assets/39547a78-1e12-482e-9096-7958d43d7fdc)

```html
<button class="ui_button_icon"><i class="ph-bold ph-diamonds-four"></i></button>
```

### `ui_button_smallicon`
![image](https://github.com/user-attachments/assets/7ccb0642-3b97-4af2-bd34-9fe974c000de)

```html
<button class="ui_button_smallicon"><i class="ph ph-flag-banner"></i></button>
```

### `ui_button_small`
![image](https://github.com/user-attachments/assets/fbdca6c1-37cb-48e7-b533-b67769f40494)

```html
<button class="ui_button_small">Small Button</button>
```

## Text
### `ui_text_header`
![image](https://github.com/user-attachments/assets/0886d673-f11b-4317-95da-5aa0c7e37b1d)

```html
<p class="ui_text_header">Header Text</p>
```

#### `ui_text_header_left`
![image](https://github.com/user-attachments/assets/db7564d5-ddc7-4523-a600-b052dcd087b3)

```html
<p class="ui_text_header_left">Header Text Left</p>
```

### `ui_text_subheader`
![image](https://github.com/user-attachments/assets/37a111c1-37ce-435f-9c81-3bdffd48b10c)

```html
<p class="ui_text_subheader">Subheader Text</p>
```

#### `ui_text_subheader_left`
![image](https://github.com/user-attachments/assets/5da6a746-226d-4aba-8b3e-dccbe430dc62)

```html
<p class="ui_text_subheader_left">Subheader Text Left</p>
```

### `ui_text_smallersubheader`
![image](https://github.com/user-attachments/assets/2a0f462d-be56-4ab7-a21a-33f452bb3de8)

```html
<p class="ui_text_smallersubheader">Smaller Subheader Text</p>
```

### `ui_text_body`
![image](https://github.com/user-attachments/assets/7c5f4077-a1c5-4b03-a707-f3207fb95194)

```html
<p class="ui_text_body">Body Text</p>
```

### `ui_text_description`
![image](https://github.com/user-attachments/assets/403561f6-a0c9-45b8-9ff0-a439cf05c970)

```html
<p class="ui_text_description">Description Text</p>
```