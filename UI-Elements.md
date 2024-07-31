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