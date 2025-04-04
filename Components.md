# Button
[Usage of a button element](https://github.com/NumisAUT/TMK-Components/blob/main/Button.html)

![Image of button component](https://github.com/NumisAUT/TMK-Components/blob/main/Images/Button.png)
## Styling Properties
### Container
```css
.button-container {
    display: flex;
    justify-content: center;
    align-items: center;
}
```
### Button Base Styles
```css
.button {
    font-family: Montserrat, sans-serif;
    background-color: #333;
    color: #fff;
    padding: 16px 24px;
    font-size: 16px;
    border: none;
    border-radius: 100px;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    text-decoration: none;
    display: inline-block;
}
```
### Hover State
```css
.button:hover {
    transform: scale(1.05);
    text-decoration: none;
    color: #fff;
    background-color: #282828;
}
```
### Colors
| State | Color Code |
|---|---|
| Default | `#333` |
| Hover | `#282828` |
| Text | `#fff` |

### Using Example
```html
<div class="button-container">
    <a href="your-link-here" class="button">
        Button Text
    </a>
</div>
```
### Technical Details
| Attribut | Value |
|---|---|
| Font | `Montserrat, sans-serif` |
| Transition | `transform 0.2s, box-shadow 0.2s` |
| Border radius | `100px` |
| Padding | `16px 24px` |
| Font size | `16px` |
***
