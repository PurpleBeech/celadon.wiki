# Thymeleaf

- https://www.thymeleaf.org

## Checkbox checked

To bind a value to the input checkbox checked attribute use the Thymelead data-th-check attribute.

```html
<input type="checkbox" name="checked" data-th-checked="${reminder.completed}" value="true">
```