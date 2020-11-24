# MVC-Model
The To-Do List App is organized according to the MVC (= Model, View, Controller) architecture. It is a design pattern with the goal of splitting an application into specific sections that all have their own purpose and therefore separating the logic of the code into three distinct parts.
### Model
The model is responsible for managing the data of the application and therefore interacts with the database in order to validate, save, update or delete data. It receives user input from the controller. 
> The Model never has to worry about handling user requests, and what to do on failure or success, as this is handled by the Controller. It only cares about interacting with the data.
### View
The View carries the presentation logic and is concerned with how to present the information that the Controller sends it. It will be the „template file“ that dynamically renders HTML based on the data the Controller sends it.
> The View never hast to worry about how to **_handle_** the final presentation of data. It only cares about how to **_present_** it.
### Controller
The Controller responds to user input and handles the request flow. It is the middleman between the Model and the View, meaning that it performs interactions on them. 
> The Controller never has to worry about how to handle the data that it receives and sends. It only needs to tell the model what to do and what to respond based on what the model returns.
<br><br>
### The Cycle
The MVC pattern runs in a cycle. The user interacts with the components of the View that are available to him. This triggers the creation of events that are sent to the controller. The controller receives this user input, optionally validates it and then passes the input to the model. The Model will then handle the data logic of this request and send its response(data) back to the Controller. The Controller then needs to interact with the View in order to render the data to the user. The View will send its final presentation back to the Controller. The Controller will then handle sending the presentation from the View back to the user.
<br><br>
[![MVC-model.png](https://i.postimg.cc/yd327MMj/MVC-model.png)](https://postimg.cc/JDmpq24H)
<br><br>
### Advantages
The MVC-Model has several advantages. Since the presentation of the data and the logic of data are completely separated, it makes:
* the development of the application become faster.
* it easier for multiple developers to collaborate and work together.
* it easier to update the application.
* it easier to debug.

***

# To-List App's MVC Architecture
### Model
In the To-Do List application, the **Model function**, contained in the `model.js` file, represents the **Model of the application**. It is responsible for managing the data of the application and receives user input from the Controller. It is responsible for all methods that manage the data(CRUD = creating, reading, updating and deleting tasks. It uses local storage to save the tasks.
### View
The **View function** that is contained in the `view.js` file represents the **View of the application**. It defines methods for displaying/presenting the data. For example it renders the corresponding routes in order to display „all“, „active“ or „completed“ tasks.
### Controller
The **Controller function**, contained in the `controller.js` file defines all user action listeners and acts as the **middleman** connecting View interactions with Model operations. It *handles all events** that occur on the page and **gives instructions** to the model and view to update the presentation of the page.

***
# Program specification
## HTML
### index.html
Is the To-do List application entry point.

***

## CSS
### index.css
Defines the CSS styles for the To-do List application.
### base.css
Defines common CSS styles.

***

## Javascript
### app.js
Sets up a brand new To-do List.

### model.js
Creates a new model instance and hooks up the storage.

* Methods:

  * #### <ins> create </ins>
    Creates a new todo model.
    * ##### Parameters:
      ```javascript
      @param {String} [title] //The title of the task
      ```
      ```javascript
      @param {function} [callback] //The callback to fire after the model is created
      ```


  * #### <ins> read </ins>
    Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look 
    that up as the ID of the model to find. Lastly, you can pass it an object to match against.
    * ##### Parameters:
      ```javascript
      @param {String|Number|Object} [query] //A query to match models against
      ```
      ```javascript
      @param {function} [callback] //The callback to fire after the model is found
      ```

  * #### <ins> update </ins>
    Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.
    * ##### Parameters:
      ```javascript
      @param {Number} id //The id of the model to update
      ```
      ```javascript
      @param {Object} data //The properties to update and their new value
      ```
      ```javascript
      @param {function} callback //The callback to fire when the update is complete.
      ```

  * #### <ins> remove </ins>
    Removes a model from storage
    * ##### Parameters:
      ```javascript
      @param {Number} id //The ID of the model to remove
      ```
      ```javascript
      @param {function} callback //The callback to fire when the removal is complete.
      ```

  * #### <ins> removeAll </ins>
    Will remove all data from storage.
    * ##### Parameters:
      ```javascript
      @param {function} callback //The callback to fire when the storage is wiped.
      ```

  * #### <ins> getCount </ins>
    Returns a count of all todos.
    * ##### Parameters:
      ```javascript
      @param {function} callback //The callback to fire when the storage is wiped.
      ```

### view.js
> Methods:


### controller.js
Takes a model and view and acts as the controller between them.

* Methods:
  * #### <ins> setView </ins>
    Loads and initialises the view
    * ##### Parameters:
      ```javascript
      @param {String} '' | 'active' | 'completed'
      ```

  * #### <ins> showAll </ins>
    An event to fire on load. Will get all items and display them in the to-do list.

  * #### <ins> showActive </ins>
    Renders all active tasks

  * #### <ins> showCompleted </ins>
    Renders all completed tasks

  * #### <ins> addItem </ins>
    An event to fire whenever you want to add an item. Simply pass in the event object and it'll handle the DOM insertion and saving of the 
    new item.

  * #### <ins> editItem </ins>
    Triggers the item editing mode.

  * #### <ins> editItemSave </ins>
    Finishes the item editing mode successfully.

  * #### <ins> editItemCancel </ins>
    Cancels the item editing mode.

  * #### <ins> removeItem </ins>
    By giving it an ID it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.
    * ##### Parameters:
      ```javascript
      @param {Number} id //The ID of the item to remove from the DOM and
      ```
  * #### <ins> removeCompletedItems </ins>
    Will remove all completed items from the DOM and storage.

  * #### toggleComplete
    Give it an ID of a model and a checkbox and it will update the item in storage based on the checkbox's state.
    * ##### Parameters:
      ```javascript
      @param {Number} id //The ID of the element to complete or uncomplete.
      ```
      ```javascript
      @param {Object} checkbox //The checkbox to check the state of complete or not.
      ```
      ```javascript
      @param {boolean|undefined} silent //Prevent re-filtering the todo items
      ```

  * #### <ins> toggleAll </ins>
    Will toggle ALL checkboxes' on/off state and completeness of models. Just pass in the event object.

  * #### <ins> _updateCount </ins>
    Updates the pieces of the page which change depending on the remaining number of todos.

  * #### <ins> _filter </ins>
    Re-filters the todo items, based on the active route.
    * ##### Parameters:
      ```javascript
      @param {boolean|undefined} force  //forces a re-painting of todo items.
      ```
  * ####  <ins> _updateFilterState </ins>
    Simply updates the filter nav's selected states



### Store.js
The Model is hooked up with the **Store function** contained in the `store.js` file, which creates a new client side storage object.

* Methods:
  * #### <ins> find </ins>
    Finds items based on a query given as a JS object
    * ##### Parameters:
      ```javascript
      @param {Object} query  //The query to match against (i.e. {foo: 'bar'})
      ```
      ```javascript
      @param {function} callback  //The callback to fire when the query has completed running
      ```
  * #### <ins> findAll </ins>
    Will retrieve all data from the collection
    * ##### Parameters:
      ```javascript
      @param {function} callback  //The callback to fire upon retrieving data
      ```
  * #### <ins> generateId </ins>
    Will generate a random id and make sure that it is unique
    * ##### Parameters:
      ```javascript
      @param {Array} todos  //The array of existing to do items to check that newly generated id's for new items are unique from existing ones
      ```
  * #### <ins> save </ins>
    Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's 
    properties
    * ##### Parameters:
      ```javascript
      @param {Object} updateData The data to save back into the DB
      ```
      ```javascript
      @param {function} callback The callback to fire after saving
      ```
      ```javascript
      @param {Number} id An optional param to enter an ID of an item to update
      ```
  * #### <ins> remove </ins>
    Will remove an item from the Store based on its ID 
    * ##### Parameters:
      ```javascript
      @param {Number} id //The ID of the item you want to remove
      ```
      ```javascript
      @param {function} callback //The callback to fire after saving
      ```
  * #### <ins> drop </ins>
    Will drop all storage and start fresh
    * ##### Parameters:
      ```javascript
      @param {function} callback //The callback to fire after dropping the data
      ```
### Helper
The `helpers.js` file declares a set of **global recurring helper functions for DOM elements**, such as `$qsa` for selecting elements.
> Functions:

| Get element(s) by CSS selector 	| addEventListener wrapper 	| Attach a handler to event for all elements that match the selector 	| Find the element's parent with the given tag name 	| Allow for looping on nodes by chaining 	|
|:------------------------------:	|:------------------------:	|:------------------------------------------------------------------:	|:-------------------------------------------------:	|:--------------------------------------:	|
|     window.qs & window.qsa     	|        window.$on        	|                          window.$delegate                          	|                   window.$parent                  	|       NodeList.prototype.forEach       	|
|                                	|                          	|                                                                    	|                                                   	|                                        	|                                               	|                                        	|