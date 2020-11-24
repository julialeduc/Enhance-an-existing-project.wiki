## Testing
Testing is an important step in development, which can help during the coding process by ensuring that all **functionalities work properly** and as expected. It also **protects the code** from any modifications that may unintentionally break it.
## Intro to Jasmine
Jasmine is an open-source **behavior-driven-development** framework. **Unit tests** are written and run to see if individual parts of an application are **working correctly**. As a result, unit tests will either **pass or fail** depending on if the code is working correctly or has a bug.
### Suites
A suite groups a set of specs(test cases). It’s used to test a specific behavior of the JavaScript code encapsulated by an object/class or a function. It’s created using the Jasmine global function ` describe() ` that takes two parameters, the **title of the test suite** and a **function that implements the actual code** of the test suite.
```javascript
describe('controller', function() { /* ... */ });
```
### Specs
A spec **declares a test case** that belongs to a test suite. This is done by calling the Jasmine global function `it()` which takes two parameters, the **title of the spec** (which describes the logic we want to test) and a **function that implements the actual test case**.
```javascript
describe('controller', function() {
    it('should show entries on start-up', function () { /* ... */ });
});
```
### Expectations
Expectations are created using the `expect()` function which takes a **value called the actual** (this can be values, expressions, variables, functions or objects etc.). Expectations **compose the spec** and are used along with matcher functions (via chaining) to define what the developer expects from a specific unit of code to perform.
<br><br>
A _**matcher function**_ compares between an **actual value** (passed to the expect() function it's chained with) and an **expected value** (directly passed as a parameter to the matcher) and returns either true or false which either passes or fails the spec.
```javascript
describe('controller', function() {
    it('should show entries on start-up', function () { 
        expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
    });
});
```
## Tests added
Besides a number of tests that were already included in the starting files, 9 additional tests were set up using Jasmine. These tests verify the following situations during the operation of the application:
### 1. Test
```javascript
it('should show entries on start-up', function () {
    // TODO: write test
    var todo = { title: 'my todo' }; // Defines a todo
    setUpModel([todo]); // Sets up the model for the todo

    subject.setView(''); // Loads and initialises the view without specifiying a route

    /* Expect the view to call the render method with the showEntries command 
    and the array of todos to be displayed */
    expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});
```
### 2. Test
```javascript
it('should show active entries', function () {
    // TODO: write test
    var todos = [
        { title: 'my todo', completed: false },
        { title: 'my second to do', completed: false }]; // Defines a todo
    setUpModel(todos); // Sets up the model for the todo

    subject.setView('#/active'); // Loads and initialises the view with the active route

    /* Expect the view to call the render method with the showEntries command 
    and the array of todos to be displayed */
    expect(view.render).toHaveBeenCalledWith('showEntries', todos);

    /* Expect the view to call the render method with the setFilter command 
    and active as parameter to filter for active todos */
    expect(view.render).toHaveBeenCalledWith('setFilter', 'active');
});
```
### 3. Test
```javascript
 it('should show completed entries', function () {
     // TODO: write test
     var todos = [
         { title: 'my todo', completed: false },
         { title: 'my second to do', completed: false }];  // Defines a todo
     setUpModel(todos); // Sets up the model for the todo

     subject.setView('#/completed'); // Loads and initialises the view with the completed route

     /* Expect the view to call the render method with the showEntries command 
     and the array of todos to be displayed */
     expect(view.render).toHaveBeenCalledWith('showEntries', todos);

     /* Expect the view to call the render method with the setFilter command 
     and completed as parameter to filter for completed todos */
     expect(view.render).toHaveBeenCalledWith('setFilter', 'completed');
 });
```
### 4. Test
```javascript
 it('should highlight "All" filter by default', function () {
     // TODO: write test
     subject.setView(''); // Loads and initialises the view without specifiying a route

     /* Expect the view to call the render method with the setFilter command 
     and no specific parameter to filter for */
     expect(view.render).toHaveBeenCalledWith('setFilter', '');
 });
```
### 5. Test
```javascript
it('should highlight "Active" filter when switching to active view', function () {
    // TODO: write test
    subject.setView('#/active'); // Loads and initialises the view with the active route

    /* Expect the view to call the render method with the setFilter command 
    and active as parameter to filter for active todos */
    expect(view.render).toHaveBeenCalledWith('setFilter', 'active');
});
```
### 6. Test
```javascript
 it('should toggle all todos to completed', function () {
     // TODO: write test
     var todos = [
         { id: 42, title: 'my todo', completed: false },
         { id: 43, title: 'my second todo', completed: false }]; // Defines a todo
     setUpModel(todos); // Sets up the model for the todo

     subject.setView(''); // Loads and initialises the view without specifiying a route

     /* NOTE: The trigger() method triggers the specified event and the default behavior of an event 
     (like form submission) for the selected elements. */

     /* View to trigger the toggleAll event with {completed: true} as parameter */
     view.trigger('toggleAll', { completed: true });

     /* Expect the model to call the update method with the id of the todo to be updated, 
     the data to update (set completed to true) and a callback funtion to update active todos to completed */
     expect(model.update).toHaveBeenCalledWith(42, { completed: true }, jasmine.any(Function));
     expect(model.update).toHaveBeenCalledWith(43, { completed: true }, jasmine.any(Function));
 });
```
### 7. Test
```javascript
 it('should update the view', function () {
     // TODO: write test
     var todos = [
         { id: 42, title: 'my todo', completed: false },
         { id: 43, title: 'my second todo', completed: false }]; 
     setUpModel(todos); // Sets up the model for the todo

     subject.setView(''); // Loads and initialises the view without specifiying a route

     /* View to trigger the toggleAll event with {completed: true} as parameter */
     view.trigger('toggleAll', { completed: true });

     /* Expect the view to call the render method with elementComplete as the command, 
     the id of the to do to render, and the state to toggle to */
     expect(view.render).toHaveBeenCalledWith('elementComplete', { id: 42, completed: true });
     expect(view.render).toHaveBeenCalledWith('elementComplete', { id: 43, completed: true });
 });
```
### 8. Test
```javascript
it('should add a new todo to the model', function () {
    // TODO: write test
    setUpModel([]); // Sets up the model 

    subject.setView(''); // Loads and initialises the view without specifiying a route

    /* View to trigger the newTodo event with a todo title of new todo */
    view.trigger('newTodo', 'new todo');

    /* Expect the model to call the create method with a todo title of new todo and a callback function */
    expect(model.create).toHaveBeenCalledWith('new todo', jasmine.any(Function));
});
```
### 9. Test
```javascript
 it('should remove an entry from the model', function () {
     // TODO: write test
     var todo = { id: 42, title: 'my todo' }; // Defines a todo
     setUpModel([todo]); // Sets up the model for the todo

     subject.setView(''); // Loads and initialises the view without specifiying a route

     /* View to trigger the itemRemove event with the to do id 42 */
     view.trigger('itemRemove', { id: 42 });

     /* Expect the model to call the remove method with the to do id of 42 and a callback function */
     expect(model.remove).toHaveBeenCalledWith(42, jasmine.any(Function));
 });
```
## Test Results
All tests were successful, as can be seen on the image below.
<br><br>
[![Bildschirmfoto-2020-11-22-um-14-40-22.png](https://i.postimg.cc/gjSBSKL8/Bildschirmfoto-2020-11-22-um-14-40-22.png)](https://postimg.cc/dZCBDrBV)