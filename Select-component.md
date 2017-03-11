Examples usage:
```html
<li-select ref="myDropdown" style="display: inline-block;" config="addClass: 'btn-flat small fa fa-align-left nocaret', removeClass: 'mimick-textfield'">
    <option value="left" class="fa fa-align-left" selected></option>
    <option value="center" class="fa fa-align-center"></option>
    <option value="right" class="fa fa-align-right"></option>
</li-select>
```

JS API
```js
// Disable/enable
this.myDropdown.disabled(true);

//Set option
this.myDropdown.setValue('center');
```