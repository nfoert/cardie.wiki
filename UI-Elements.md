This page describes how to use all of the UI elements defined in `ui.css`.

You can see all of the UI elements and how they work on different screen sizes at `http://<local Cardie server>/ui`.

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

## Image
### `ui_image_generic`
![image](https://github.com/user-attachments/assets/ea3e598f-c021-4e71-b432-acaab5161d08)

```html
<img class="ui_image_generic" style="width: 500px;" src="https://raw.githubusercontent.com/nfoert/cardie/development/repo/images/cardie.png">
```

## Status Boxes
### `ui_status_info`
![image](https://github.com/user-attachments/assets/c918af3b-ea0f-4d7c-aa4f-8ea01975f0ff)

```html
<div class="ui_status_info">
    <i class="ph-bold ph-info ui_status_icon"></i>
    <p class="ui_status_text">Information status box</p>
</div>
```

### `ui_status_warning`
![image](https://github.com/user-attachments/assets/dfab1e23-f73d-43b8-8798-85c33655d1a8)

```html
<div class="ui_status_warning">
    <i class="ph-bold ph-warning ui_status_icon"></i>
    <p class="ui_status_text">Warning status box</p>
</div>
```

### `ui_status_critical`
![image](https://github.com/user-attachments/assets/d1330d5c-0cc7-461c-9015-d135269cb8c8)

```html
<div class="ui_status_critical">
    <i class="ph-bold ph-warning-octagon ui_status_icon"></i>
    <p class="ui_status_text">Critical status box</p>
</div>
```

## Text Areas
### `ui_input_generic`
![image](https://github.com/user-attachments/assets/01c7bab5-363c-4e37-8f00-9606c68cb66c)

```html
<input type="text" class="ui_input_generic"></input>
```

## Spacers
### `ui_spacer`
![image](https://github.com/user-attachments/assets/ca470e34-b528-42aa-80f6-79c267079eb8)

```html
<div class="ui_spacer"></div>
```

## Separators
### `ui_separator_vertical`
![image](https://github.com/user-attachments/assets/5e9d29bc-07bf-4f12-b53f-50d2ab378374)

```html
<div class="ui_separator_vertical"></div>
```

### `ui_separator_horizontal`
![image](https://github.com/user-attachments/assets/d2d10355-38ac-47dc-aba2-5bc96207d356)

```html
<div class="ui_separator_horizontal"></div>
```