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
In the To-Do List application, the **Model function**, contained in the `model.js` file, represents the **Model of the application**. It defines the methods for creating, updating and deleting tasks. 
### Storage
The Model is hooked up with the **Store function** contained in the `store.js` file, which acts as a **database**. The data however is not stored in a real database but in the **local storage** of the browser.
### View
The **View function** that is contained in the `view.js` file represents the **View of the application**. It listens for different events on the page and „updates“ the appearance of the app, thanks to the **Template function** that is contained in the `template.js` file.
### Controller
The **Controller function**, contained in the `controller.js` file acts as the **middleman** between the model, template and view. It **handles the events** that occur on the page in order to **give instructions** to the model and template and in return asks the view to update the presentation of the page.
### App
The Todo function inside the `app.js`file generates an **instance of each** of the functions (_store_, _model_, _template_, _view_, _controller_) during its own instantiation.
### Helper
The `helpers.js` file declares a set of **global recurring methods**, such as `$qsa` for selecting elements.