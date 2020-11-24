This audit performance will allow us to identify the common problems that (might) affect the todolistme.net website’s performance and thus to formulate recommendations applicable to our application for its future developments.

# [todolistme.net](http://todolistme.net/) - Audit Report

[![todolistmeapp.png](https://i.postimg.cc/VNGJWRcj/todolistmeapp.png)](https://postimg.cc/gwhcY3jJ)

todolistme.net is hardly comparable to our to-do list application, since the scope of functionality differs from one application to another. Our to-do list application is a basic application that consists of a single list of tasks to be managed, while todolistme.net in addition offers the following functionalities:
 
* registration
* synchronizing lists
* printing lists
* managing multiple lists
* sorting tasks (for example alphabetically)
* drag and drop reordering of tasks and lists

## Audit Results

[![competitor-performance-overview.png](https://i.postimg.cc/fTjVkZkt/competitor-performance-overview.png)](https://postimg.cc/Yh0ry56M)

## Performance Metrics
The Performance Metrics include 6 different metrics capturing some aspect of page load speed. The overall performance score is **29%**.

* #### First Contentful Paint: **1.3 s**
> measures how long it takes the browser to render the first piece of DOM content after a user navigates to your page.

* #### Time to Interactive: **7.2 s**
> measures how long it takes a page to become fully interactive.

* #### Speed Index: **4.3 s**
> measures how quickly content is visually displayed during page load.

* #### Total Blocking Time: **4,490 ms**
> measures the total amount of time that a page is blocked from responding to user input, such as mouse clicks, screen taps, or keyboard presses.

* #### Largest Contentful Paint: **2.1 s**
> measures when the largest content element in the viewport is rendered to the screen.

* #### Cumulative Layout Shift: **0.433**
> measures the sum total of all individual layout shift scores for every unexpected layout shift that occurs during the entire lifespan of the page. A layout shift occurs any time a visible element changes its position from one rendered frame to the next.

## Loading 
* Page Loading Time - 9.42 s
* DOM Content Loaded Time - 2.14 s
* Number Of Requests Sent - 92
* Amount of Data Transferred - 120 KB

[![competitor-loading.png](https://i.postimg.cc/bwWBY8j7/competitor-loading.png)](https://postimg.cc/NK84b3FD)

## User Interactions

#### Adding a task: 0.985 s
[![competitor-addtask.png](https://i.postimg.cc/9QGzBdBz/competitor-addtask.png)](https://postimg.cc/MnpW6jN8)

#### Deleting a task: 1.204 s
[![competitor-Deletetask.png](https://i.postimg.cc/ZqNkNHPD/competitor-Deletetask.png)](https://postimg.cc/rdqYXSPS)

#### Toggling a task: 1.153 s
[![competitor-toggletask.png](https://i.postimg.cc/j5T17bSL/competitor-toggletask.png)](https://postimg.cc/94xb6sTh)

## Memory Usage
#### Total Amount of Memory Used: 44.48 MB
[![competitor-memory.png](https://i.postimg.cc/ZYs1f0YS/competitor-memory.png)](https://postimg.cc/Yjgn0rmn)

## Performance Concerns
* The performance of the site is problematic regarding the  loading time of **9.42** seconds. The RAIL Model, a user-Centric Model for performance, specifies that the interactive content’s loading time should be less than 5 seconds.

* The main thread (where a browser processes user events and paints) is being kept busy for longer than 4 seconds by multiple tasks. For Example the Script Evaluation Loading Time alone exceeds the 4 second mark. This may lead to the web page not responding to user interactions, which negatively impacts the overall user experience.

* Use of Third-party code, such as the jQuery CDN, additionally significantly impacts the load performance, blocking the main thread for more than 4 ms.

* External scripts, such as page adds, are being dynamically injected via `document.write()`  which also delays the page load time by tens of seconds.

* A variety of images does not have an explicit width and height defined, which causes layout shifts (occurs any time a visible element changes its position from one rendered frame to the next) and thus negatively affects the Cumulative Layout Shift Metric.

* Multiple Javascript files, mainly external scripts, take a long time to execute. The external script `widgets.js` alone takes more than 5ms to be executed, evaluated, and parsed. The overall Javascript execution time is 7.9s, and significantly slows down the page performance.

* Multiple Static Assets, such as images, are not being cached at all,  which slows down the page load time on repeat visits.

* The application does not use HTTPS. All sites should be protected with HTTPS, even ones that don't handle sensitive data. HTTPS prevents intruders from tampering with or passively listening in on the communications between the app and its users.

## Opportunities

* Consider removing Third Party Code if it doesn't add clear value to the site or self-hosting the script if the third-party server is slow.
 
* Move critical code to an inline script and load non-critical code (Third Party Code) using the async or defer attribute to avoid document parsing being blocked.

* Consider removing all uses of document.write() in the code and try using asynchronous loading instead.

* Consider including width and height size attributes on all images. Alternatively, reserve the required space with CSS aspect ratio boxes. This approach ensures that the browser can allocate the correct amount of space in the document while the image is loading.

* Consider minifying all JavaScript/jQuery files in order to reduce JavaScript execution time.

* Consider enabling HTTPS and using HTTP/2 over HTTP/1.1.

* Consider resolving all Browser problems logged to the console.

* Consider enabling HTTP caching to speed up the page load time on repeat visits.

# [To-do List App](https://keen-kilby-978c4a.netlify.app/) - Audit Report

## Audit Results

[![todo-performancescore.png](https://i.postimg.cc/zv8vH9T7/todo-performancescore.png)](https://postimg.cc/0MXPLXWK)

## Performance Metrics
The overall performance score is 85%.

* #### First Contentful Paint: **1.5 s**

* #### Time to Interactive: **1.5 s**

* #### Speed Index: **1.7 s**

* #### Total Blocking Time: **0 ms**

* #### Largest Contentful Paint: **1.5 s**

* #### Cumulative Layout Shift: **0.015**

## Loading
* Page Loading Time - 1.74 s
* DOM Content Loaded Time - 1.56 s
* Number Of Requests Sent - 12
* Amount of Data Transferred - 16.1 KB

[![todo-loading.png](https://i.postimg.cc/DwZgbNg7/todo-loading.png)](https://postimg.cc/HVq5qBRN)

## User Interactions

#### Adding a Task: 0.102 s
[![todo-addtask.png](https://i.postimg.cc/cCKVBcwz/todo-addtask.png)](https://postimg.cc/zHrtJKdw)

#### Deleting a task: 0.100 s
[![todo-deletetask.png](https://i.postimg.cc/XJZbs30x/todo-deletetask.png)](https://postimg.cc/qhdS7PqC)

#### Toggling a task: 0.120 s
[![todo-toggletask.png](https://i.postimg.cc/qvjH0gJj/todo-toggletask.png)](https://postimg.cc/bZDB9y2t)

#### Toggling all tasks: 0.118 s
[![todo-toggleall.png](https://i.postimg.cc/gjqBDBrN/todo-toggleall.png)](https://postimg.cc/y3xP6jmZ)

## Memory Usage
#### Total Amount of Memory Used: 9.98 MB
[![todo-memory.png](https://i.postimg.cc/3xZR0g7h/todo-memory.png)](https://postimg.cc/bZs8KSsV)

## Performance Concerns

* The performance of the site is solid regarding the loading time of **1.74** seconds. The RAIL Model, a user-Centric Model for performance, specifies that the interactive content’s loading time should be less than 5 seconds.

* 10 Critical Chaining requests (series of dependent network requests important for page rendering) were found, delaying the page load by 940 ms.

* Some JavaScript and CSS files are not minified.

## Opportunities

* Consider minimizing the number of critical resources: eliminate them, defer their download, mark them as async, and so on.

* Consider minifiying all Javascript and CSS files.

* Consider using HTTP/2 over HTTP/1.1.


# Comparison of both Audit Reports

## Loading Performance

|                            | to-do list app | todolistme app |
|----------------------------|:--------------:|:--------------:|
| Page Loading Time          |     1.74 s     |     9.42 s     |
| DOM Content Loaded Time    |     1.56 s     |     2.14 s     |
| Number Of Requests Sent    |       12       |       92       |
| Amount of Data Transferred |     16.1 KB    |     120 KB     |
| Total Memory Usage         |     9.98 MB    |    44.48 MB    |

## User Interactions

|                    | to-do list app |        todolistme app       |
|--------------------|:--------------:|:---------------------------:|
| Adding a task      |     0.102 s    |           0.985 s           |
| Deleting a task    |     0.100 s    |           1.204 s           |
| Toggling a task    |     0.120 s    |           1.153 s           |
| Toggling all tasks |     0.118 s    | functionality not available |

## Performance Metrics

|                          | to-do list app | todolistme app |
|:------------------------:|:--------------:|:--------------:|
|  First Contentful Paint  |      1.5 s     |      1.3 s     |
|    Time to Interactive   |      1.5 s     |      7.2 s     |
|        Speed Index       |      1.7 s     |      4.3 s     |
|    Total Blocking Time   |      0 ms      |    4,490 ms    |
| Largest Contentful Paint |      1.5 s     |      2.1 s     |
|  Cumulative Layout Shift |      0.015     |      0.433     |

## Advantages & Diasadvantages

   ### To-do List App:

| Advantages                              | Disadvantages             |
|-----------------------------------------|---------------------------|
| + Fast Loading and Operating            | - Local Storage Only      |
| + Low Memory Consumption                | - Limited Functionalities |
| + Basic functionality & Easy To Use     |                           |
| + Low Data transfer                     |                           |
| + Clean, Readable & Well Commented Code |                           |
| + MVC-model (Maintainable Code)         |                           |
| + Minimalistic Design                   |                           |


  ### Todolistme App:

| Advantages                                  | Disadvantages                                            |
|---------------------------------------------|----------------------------------------------------------|
| + Plenty Additional Functionalities         | - Slow Loading Time                                      |
| + Data Can Be Saved Remotely (Registration) | - High Memory Consumption                                |
|                                             | - Multiple Third Party Script Requests                   |
|                                             | - Google Ads Delay Loading Time & Increase Data Transfer |
|                                             | - Code unorganized & not maintainable                    |