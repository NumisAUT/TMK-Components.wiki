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

## Usage Example
```html
<div class="button-container">
    <a href="your-link-here" class="button">
        Button Text
    </a>
</div>
```
## Technical Details
| Attribut | Value |
|---|---|
| Font | `Montserrat, sans-serif` |
| Transition | `transform 0.2s, box-shadow 0.2s` |
| Border radius | `100px` |
| Padding | `16px 24px` |
| Font size | `16px` |
***
# List
[Usage of a button element](https://github.com/NumisAUT/TMK-Components/blob/main/List.html)

![Image of button component](https://github.com/NumisAUT/TMK-Components/blob/main/Images/List.png)
## Styling Properties
### Container
```css
.list-container {
    font-family: Montserrat, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
}
```
### List Wrapper
```css
.list {
    width: 100%;
    text-align: start;
    max-width: 1000px;
}
```
### Header Styles
```css
.list h2 {
    margin: 0px 0px 16px 0px;
    font-size: 24px;
    color: #333;
}
```
### List Item Styles
```css
.list ul {
    list-style: none;
    padding: 0;
    margin: 0;
}

.list li {
    background: #f3f3f9;
    padding: 12px;
    margin: 5px 0;
    border-radius: 6px;
    font-size: 16px;
    color: #333;
    transition: transform 0.2s, box-shadow 0.2s;
}

.list li:hover {
    transform: scale(1.05);
    color: #fff;
    background-color: #333;
}
```
### Colors
| Element | Value | Hover |
|---|---|---|
| List Item Background | `#F3F3F9` | `#333` |
| List Item Text | `#333` | `#FFF` |
| Headers | `#333` | - |
## Usage Example
```html
<div class="list-container">
    <div class="list">
        <h2>Header 1</h2>
        <ul>
            <li>Entry 1</li>
            <li>Entry 2</li>
            <li>Entry 3</li>
        </ul>
    </div>
</div>
```
## Technical Details
| Attribut | Value |
|---|---|
| Font | `Montserrat, sans-serif` |
| Transition | `transform 0.2s, box-shadow 0.2s` |
| Border radius | `100px` |
| Padding | `16px 24px` |
| Font size | `16px` |
| Font size | `16px` |
## Spacing
| Attribut | Value |
|---|---|
| Section spacing | `32px` |
| Header bottom margin | `16px` |
| List item vertical margin | `5px` |
***
