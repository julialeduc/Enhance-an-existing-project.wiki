### Four bugs in the starting code were found by manual testing and automatic Jasmine based testing and fixed.

***
### 1. A Typo that kept to do's from being added to the to do list (view)
Location: _**controller.js**_ line 95
```javascript
Controller.prototype.adddItem = function (title) {
```
was replaced with:
```javascript
Controller.prototype.addItem = function (title) {
```

***
### 2. A potential conflict between duplicate id's: id's were generated randomly without checking their uniqueness, which could have lead to to do items with identical id's.
Location: _**store.js**_ line 84-90
```javascript
var newId = ""; 
var charset = "0123456789";

for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```
was replaced with:
```javascript
Store.prototype.generateId = function (todos) {
    var newId = "";
    var charset = "0123456789";

    for (var i = 0; i < 6; i++) {
        newId += charset.charAt(Math.floor(Math.random() * charset.length));
    }

    if(this.isExistent(todos, newId)) {
        this.generateId();
    }

    return newId;
}

Store.prototype.isExistent = function (todos, newId) {
    todos.find(function (todo) {
        if (todo.id == newId) {
            return true;
        }
    })
    return false;
}

```

***
## 3. A missing id for the toggle-all input kept checkbox from being able to toggle to do's. 
Location: _**index.html**_ line 16
```html
<input class="toggle-all" type="checkbox">
```
was replaced with:
```html
<input id="toggle-all" class="toggle-all" type="checkbox">
```

***
## 4. Unnecessary code and console.log was removed. 
Location: _**controller.js**_ line 165-169
```javascript
items.forEach(function(item) {
	if (item.id === id) {
		console.log("Element with ID: " + id + " has been removed.");
	}
});
```
was removed