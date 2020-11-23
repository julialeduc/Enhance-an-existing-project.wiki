## MVC-Model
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
### The Cycle
The MVC pattern runs in a cycle. The user interacts with the components of the View that are available to him. This triggers the creation of events that are sent to the controller. The controller receives this user input, optionally validates it and then passes the input to the model. The Model will then handle the data logic of this request and send its response(data) back to the Controller. The Controller then needs to interact with the View in order to render the data to the user. The View will send its final presentation back to the Controller. The Controller will then handle sending the presentation from the View back to the user.

[![MVC-model.png](https://i.postimg.cc/yd327MMj/MVC-model.png)](https://postimg.cc/JDmpq24H)
### Advantage
The MVC-Model has several advantages. Since the presentation of the data and the logic of data are completely separated, it makes:
* the development of the application become faster.
* it easier for multiple developers to collaborate and work together.
* it easier to update the application.
* it easier to debug.

***

## To-List App's MVC Architecture
### Model
In the To-Do List application, the **Model function**, contained in the `model.js` file, represents the **Model of the application**. It is responsible for managing the data of the application and receives user input from the Controller. It is responsible for all methods that manage the data(CRUD = creating, reading, updating and deleting tasks. It uses local storage to save the tasks.
### View
The **View function** that is contained in the `view.js` file represents the **View of the application**. It defines methods for displaying/presenting the data. For example it renders the corresponding routes in order to display „all“, „active“ or „completed“ tasks.
### Controller
The **Controller function**, contained in the `controller.js` file defines all user action listeners and acts as the **middleman** connecting View interactions with Model operations. It *handles all events** that occur on the page and **gives instructions** to the model and view to update the presentation of the page.

***
# Files & their Methods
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

***

### model.js
Creates a new model instance and hooks up the storage.
> Methods:

|           create          	|                  read                 	|      update      	|             remove            	|            removeAll           	|           getCount           	|
|:-------------------------:	|:-------------------------------------:	|:----------------:	|:-----------------------------:	|:------------------------------:	|:----------------------------:	|
| Creates a new todo model. 	| Finds and returns a model in storage. 	| Updates a model. 	| Removes a model from storage. 	| Removes all data from storage. 	| Returns a count of all todos 	|

> Parameters:
### create
```javascript
@param {String} [title] //The title of the task
```
```javascript
@param {function} [callback] //The callback to fire after the model is created
```
### read
```javascript
@param {String|Number|Object} [query] //A query to match models against
```
```javascript
@param {function} [callback] //The callback to fire after the model is found
```
### update
```javascript
@param {Number} id //The id of the model to update
```
```javascript
@param {Object} data //The properties to update and their new value
```
```javascript
@param {function} callback //The callback to fire when the update is complete.
```
### remove
```javascript
@param {Number} id //The ID of the model to remove
```
```javascript
@param {function} callback //The callback to fire when the removal is complete.
```
### removeAll
```javascript
@param {function} callback //The callback to fire when the storage is wiped.
```
### getCount
```javascript
@param {function} callback //The callback to fire when the storage is wiped.
```
***

### view.js
> Methods:

***

### controller.js
Takes a model and view and acts as the controller between them.
> Methods:

|             setView             	|                        showAll                        	|         showActive        	|         showCompleted        	|                       addItem                      	|             editItem            	|
|:-------------------------------:	|:-----------------------------------------------------:	|:-------------------------:	|:----------------------------:	|:--------------------------------------------------:	|:-------------------------------:	|
| Loads and initialises the view. 	| Will get all items and display them in the todo-list. 	| Renders all active tasks. 	| Renders all completed tasks. 	| An event to fire whenever you want to add an item. 	| Triggers the item editing mode. 	|
|                                              	|                                	|                                                                                    	|                                                           	|                                                                     	|                                                                      	|

***

|                 editItemSave                 	|         editItemCancel         	|                                     removeItem                                     	|                    removeCompletedItems                   	|                            toggleComplete                           	|                               toggleAll                              	|
|:--------------------------------------------:	|:------------------------------:	|:----------------------------------------------------------------------------------:	|:---------------------------------------------------------:	|:-------------------------------------------------------------------:	|:--------------------------------------------------------------------:	|
| Finishes the item editing mode successfully. 	| Cancels the item editing mode. 	| Finds the DOM element matching that ID and remove it from the DOM and the storage. 	| Will remove all completed items from the DOM and storage. 	| Will update the item      in storage based on the checkbox's state. 	| Will toggle all checkboxes' on/off state and completeness of models. 	|
|                                              	|                                	|                                                                                    	|                                                           	|                                                                     	|                                                                      	|
***

### Store.js
The Model is hooked up with the **Store function** contained in the `store.js` file, which creates a new client side storage object.
> Methods:

|                        find                        	|                   findAll                   	|                 save                	|                        remove                       	|                  drop                  	|                         generateId                         	|
|:--------------------------------------------------:	|:-------------------------------------------:	|:-----------------------------------:	|:---------------------------------------------------:	|:--------------------------------------:	|:----------------------------------------------------------:	|
| Finds items based on a query given as a JS object. 	| Will retrieve all data from the collection. 	| Will save the given data to the DB. 	| Will remove an item from the Store based on its ID. 	| Will drop all storage and start fresh. 	| Will generate a random id and make sure that it is unique. 	|
|                                                    	|                                             	|                                     	|                                                     	|                                        	|                                                            	|

***


### Helper
The `helpers.js` file declares a set of **global recurring helper functions for DOM elements**, such as `$qsa` for selecting elements.
> Functions:

| Get element(s) by CSS selector 	| addEventListener wrapper 	| Attach a handler to event for all elements that match the selector 	| Find the element's parent with the given tag name 	| Allow for looping on nodes by chaining 	|
|:------------------------------:	|:------------------------:	|:------------------------------------------------------------------:	|:-------------------------------------------------:	|:--------------------------------------:	|
|     window.qs & window.qsa     	|        window.$on        	|                          window.$delegate                          	|                   window.$parent                  	|       NodeList.prototype.forEach       	|
|                                	|                          	|                                                                    	|                                                   	|                                        	|                                               	|                                        	|