# Day 1 -- Introduction to Web Fundamentals

## Full Stack Developer Learning Notes

> **Learning format:** What it is • Why we use it • How it works •
> Real-time analogy • Real-world website use cases • Interview answers •
> Important points

------------------------------------------------------------------------

# 1. Introduction to Web Fundamentals

## 1.1 What are Web Fundamentals?

**Definition:**

Web fundamentals are the basic concepts, technologies, and principles
used to understand how websites and web applications are created,
accessed, and operated over the internet.

**In simple words:**

Web fundamentals explain how a website works, how browsers communicate
with servers, how data is transferred, and how users interact with web
applications.

## 1.2 Technologies involved

### HTML -- Structure

HTML defines the structure and content of a webpage, such as headings,
paragraphs, images, buttons and forms.

### CSS -- Styling

CSS controls the appearance of a webpage, including colors, fonts,
layouts, spacing and responsiveness.

### JavaScript -- Behaviour

JavaScript makes webpages interactive, such as handling button clicks,
form validation, API calls and dynamic content.

## 1.3 Why do we need Web Fundamentals?

Imagine you are developing an e-commerce application like Amazon.

You need to understand:

-   How the browser displays products.
-   How users interact with buttons and forms.
-   How product information comes from the server.
-   How login authentication works.
-   How information is stored in a database.
-   How the browser communicates with the backend.

Without understanding web fundamentals, it becomes difficult to
understand how frontend and backend technologies work together.

## 1.4 How does the Web work?

Example: You open `www.amazon.in` in Google Chrome.

1.  **User enters a URL:** You enter `https://www.amazon.in` in the
    browser.
2.  **DNS resolution:** DNS (Domain Name System) converts a
    human-readable domain name into an IP address.
3.  **Browser establishes a connection:** The browser establishes a
    connection with the server. For HTTPS websites, this involves TLS
    security negotiation.
4.  **Browser sends an HTTP request:** The browser sends a request to
    the web server asking for the required webpage.
5.  **Server processes the request:** The server receives the request,
    executes the required backend logic and may communicate with a
    database.
6.  **Server sends an HTTP response:** The server returns the requested
    resources, such as HTML, CSS, JavaScript or data.
7.  **Browser renders the webpage:** The browser processes HTML, CSS and
    JavaScript and displays the webpage to the user.

**Important:** This is a simplified flow. Modern websites may use CDNs,
caches, APIs and multiple backend services.

## 1.5 Real-time analogy -- Restaurant

Imagine you visit a restaurant.

  Web concept     Restaurant example
  --------------- -------------------------------------------
  Client          Customer
  Browser         Customer's menu interface
  HTTP Request    Customer placing an order
  Server          Waiter coordinating the order
  Backend logic   Kitchen processing the order
  Database        Restaurant's stored inventory and records
  HTTP Response   Waiter bringing the food
  Webpage         Food displayed to the customer

The customer selects food, gives the order to the waiter, the waiter
communicates with the kitchen, the kitchen prepares the food, and the
waiter delivers it.

Similarly, a browser sends a request to a server, the server processes
it and returns a response.

## 1.6 Real-world website use cases

-   **Amazon:** Product listings, shopping cart, user authentication and
    order management.
-   **Netflix:** User profiles, movie recommendations, video streaming
    and subscription management.
-   **YouTube:** Video uploads, search functionality, likes, comments
    and real-time user interactions.

## 1.7 Interview-ready answer

**Question: What are Web Fundamentals?**

"Web fundamentals are the basic concepts and technologies used to
understand how websites and web applications work over the internet.

They include HTML, CSS and JavaScript on the frontend, along with
concepts such as client-server architecture, HTTP/HTTPS, DNS, browsers
and web servers.

For example, when a user opens an e-commerce website, the browser sends
a request to the server. The server processes the request, communicates
with the database if required, and sends a response back to the browser.
Finally, the browser renders the webpage.

Understanding these fundamentals helps developers build, debug and
maintain efficient web applications."

## 1.8 Important points to remember

-   HTML = Structure.
-   CSS = Presentation.
-   JavaScript = Behaviour.
-   Browser = Client.
-   Server = Processes requests.
-   DNS = Domain name to IP address.
-   HTTP/HTTPS = Communication protocols.
-   Database = Stores application data.

------------------------------------------------------------------------

# 2. Static vs Dynamic Websites

## 2.1 What is a Static Website?

**Definition:**

A static website is a website where the content is fixed and delivered
to the user exactly as stored on the server, without generating
personalized content for each request.

**In simple words:**

A static website displays predefined content. Unless a developer updates
the files, the content generally remains the same for every visitor.

### Why do we use Static Websites?

-   Fast loading speed.
-   Easy to develop and maintain.
-   Less server-side processing.
-   Lower hosting costs.
-   Suitable for websites with fixed content.

### How does a Static Website work?

Example: A portfolio website.

1.  You enter the website URL in your browser.
2.  The browser sends an HTTP request to the web server.
3.  The server finds the requested HTML, CSS and JavaScript files.
4.  The server sends those files to the browser.
5.  The browser processes the files.
6.  The webpage is displayed.

**Important:** The server doesn't need to execute backend application
logic or fetch database records to generate the page for every request.

### Real-time analogy -- Printed Newspaper

-   The newspaper content is already printed.
-   Every person receives the same printed news.
-   The content doesn't change when a different person reads it.
-   To update the news, a new edition must be printed.

Similarly, a static website displays predefined content until its files
are updated.

### Real-world website use cases

-   **Personal portfolio:** Displays developer information, skills,
    projects and contact details.
-   **Restaurant website:** Displays restaurant information, address,
    menu and opening hours.
-   **Company landing page:** Displays company details, services and
    business information.

## 2.2 What is a Dynamic Website?

**Definition:**

A dynamic website is a website that generates or updates content based
on user interactions, user information, database records or other
changing data.

**In simple words:**

A dynamic website displays different or updated content depending on the
user's actions and the available data.

### Why do we use Dynamic Websites?

-   To display real-time or frequently changing information.
-   To provide personalized user experiences.
-   To manage user authentication.
-   To perform CRUD operations.
-   To retrieve and update database records.
-   To support complex business operations.

### How does a Dynamic Website work?

Example: An e-commerce application.

1.  You open the website.
2.  You enter a search keyword.
3.  The frontend sends an API request to the backend.
4.  The backend receives the request.
5.  The backend communicates with the database.
6.  The database returns matching product information.
7.  The backend sends the response to the frontend.
8.  The frontend displays the products.

### Real-time analogy -- Restaurant with a Kitchen

-   Customer orders food.
-   Waiter sends the order to the kitchen.
-   Chef prepares the food.
-   Waiter delivers the food.
-   Different customers can receive different dishes.

Similarly, a dynamic website generates or retrieves content based on the
user's request.

### Real-world website use cases

-   **Amazon:** Product search, shopping cart, personalized
    recommendations and order tracking.
-   **Netflix:** Personalized movie recommendations, watch history, user
    profiles and subscription information.
-   **Online banking:** Account balance, transaction history, money
    transfers and customer-specific information.

## 2.3 Difference Between Static and Dynamic Websites

  -----------------------------------------------------------------------
  Feature                 Static Website          Dynamic Website
  ----------------------- ----------------------- -----------------------
  Content                 Mostly fixed            Changes based on data
                                                  or interactions

  Database                Not required            Often required

  Backend                 Not necessarily         Commonly required
                          required                

  Speed                   Usually faster to serve Depends on processing
                                                  and architecture

  Personalization         Limited                 Supports
                                                  personalization

  Development             Relatively simple       More complex

  Maintenance             Update files manually   Can update data through
                          or through deployment   application features

  Example                 Portfolio               E-commerce application
  -----------------------------------------------------------------------

**Important interview point:** A static website can still contain
JavaScript interactions, and a dynamic website can use static HTML
files. The main difference is how the content is generated and updated,
not simply whether JavaScript or a database exists.

## 2.4 Practical MERN Stack Example

### Static approach

You manually write product information inside an HTML file.

``` html
<div>
  <h2>iPhone 17</h2>
  <p>Price: ₹80,000</p>
</div>
```

Every time the product information changes, you need to update the
content in your source files and deploy the changes.

### Dynamic approach

You store products in MongoDB and retrieve them through an Express API.

**Backend:**

``` javascript
app.get("/products", async (req, res) => {
  const products = await Product.find();

  res.json(products);
});
```

**Frontend:**

``` javascript
const response = await fetch("/products");

const products = await response.json();

console.log(products);
```

Now, whenever you add or update products in MongoDB, the application can
retrieve the latest data without manually changing the HTML file.

This is one of the common approaches used in MERN stack applications.

## 2.5 Interview-ready answers

**Q1. What is the difference between static and dynamic websites?**

"A static website displays predefined content that generally remains the
same for every visitor. It mainly uses HTML, CSS and JavaScript files
served directly to the browser.

A dynamic website generates or updates content based on user
interactions, application logic or database information.

For example, a personal portfolio is generally a static website, whereas
an e-commerce application like Amazon is dynamic because products, user
accounts, shopping carts and orders depend on changing data."

**Q2. Can we build a dynamic website without a database?**

Yes. A dynamic website does not always require a database. It can
generate content using JavaScript, external APIs, files or server-side
logic.

**Q3. Can a static website use JavaScript?**

Yes. Static websites can use JavaScript for animations, form validation,
dropdowns and interactive features. Static refers to content generation,
not the absence of JavaScript.

**Q4. Is React a static or dynamic technology?**

React is a frontend library used to build interactive user interfaces.
React applications can be rendered statically, dynamically on the
server, or in the browser. It depends on the application architecture.

## 2.6 Important points to remember

-   Static website = Predefined content.
-   Dynamic website = Content generated or updated using data and
    application logic.
-   Static websites don't necessarily need backend servers or databases.
-   Dynamic websites commonly use frontend, backend and databases.
-   Both can use HTML, CSS and JavaScript.

------------------------------------------------------------------------

# 3. Client--Server Architecture

## 3.1 What is Client--Server Architecture?

**Definition:**

Client--Server Architecture is a software architecture in which two main
components, a client and a server, communicate with each other over a
network to exchange information and provide services.

**In simple words:**

-   Client sends a request.
-   Server receives and processes the request.
-   Server sends a response.
-   Client displays the response to the user.

Example: When you log in to Amazon, your browser sends your login
details to the server. The server validates the details and sends back a
response.

## 3.2 Why do we use Client--Server Architecture?

Client-server architecture helps us:

1.  **Separation of responsibilities:** Frontend handles user
    interactions, while backend handles business logic.
2.  **Centralized data management:** Application data can be managed on
    the server.
3.  **Security:** Sensitive operations and database credentials can
    remain on the backend.
4.  **Scalability:** Multiple clients can communicate with the same
    backend infrastructure.
5.  **Reusability:** The same backend APIs can serve web applications
    and mobile applications.
6.  **Maintainability:** Frontend and backend can be developed and
    maintained independently.

## 3.3 Main components

### A. Client

**Definition:** A client is a device or application that sends requests
to a server to access information or services.

Examples:

-   Google Chrome.
-   Mozilla Firefox.
-   Mobile applications.
-   Desktop applications.

**Why do we use it?**

The client provides an interface through which users interact with the
application.

**Example:** When you open your React application and click the Login
button, the browser acts as the client.

### B. Server

**Definition:** A server is a computer or software application that
receives client requests, processes them and sends responses.

Examples:

-   Node.js with Express.js.
-   Java with Spring Boot.
-   Python with Django.

**Why do we use it?**

-   Process business logic.
-   Validate user input.
-   Authenticate users.
-   Communicate with databases.
-   Send responses to clients.

**Example:** When a user submits login details, the Express server
validates those details and checks the user record in MongoDB.

### C. Database

**Definition:** A database is an organized system used to store,
retrieve, update and delete application data.

Examples:

-   MongoDB.
-   MySQL.
-   PostgreSQL.
-   Oracle Database.

**Why do we use it?**

A database stores information such as user information, product details,
orders, payment records and shopping cart information.

## 3.4 How does Client--Server Architecture work?

Example: User Login in a MERN stack application.

1.  **User interacts with React frontend:** User enters email and
    password and clicks Login.
2.  **Frontend sends an HTTP request:** React sends a POST request to
    the backend API using Axios or Fetch.
3.  **Express server receives the request:** The backend receives the
    request through an API endpoint.
4.  **Backend validates user information:** The server checks whether
    the email exists and compares the submitted password with the stored
    password hash using bcrypt.
5.  **Server communicates with MongoDB:** The backend retrieves the user
    record from the database.
6.  **Server sends a response:** If authentication succeeds, the server
    returns a success response, typically with a token or secure session
    cookie.
7.  **Frontend displays the result:** React receives the response and
    navigates the user to the dashboard.

### Example frontend request

``` javascript
axios.post("/api/auth/login", {
  email,
  password
});
```

### Example backend route

``` javascript
app.post("/api/auth/login", loginUser);
```

## 3.5 Real-time analogy -- Restaurant

  Client--Server concept   Restaurant example
  ------------------------ ----------------------------------
  Client                   Customer
  Request                  Customer placing an order
  Server                   Waiter coordinating the order
  Backend processing       Kitchen preparing food
  Database                 Restaurant inventory and records
  Response                 Waiter delivering the food
  User interface           Food presented to customer

The customer places an order, the waiter receives it, the kitchen
prepares the food, and the waiter delivers it.

Similarly, a client sends a request to the server, the server processes
it and returns a response.

*Note: The analogy is simplified. In real applications, the server
performs the coordination and business logic directly or through other
services.*

## 3.6 What is Request and Response?

### Request

**Definition:** A request is a message sent by the client to the server
asking it to perform an operation or provide information.

Example:

``` http
GET /api/products HTTP/1.1
Host: example.com
```

This asks the server to return product information.

### Response

**Definition:** A response is a message sent by the server back to the
client containing the result of the request.

Example:

``` http
HTTP/1.1 200 OK
Content-Type: application/json
```

``` json
{
  "message": "Products fetched successfully",
  "products": [
    {
      "name": "Laptop",
      "price": 50000
    }
  ]
}
```

The browser or frontend application receives this response and displays
the product information.

## 3.7 What are HTTP Methods?

HTTP methods define what operation the client wants the server to
perform.

  Method   Purpose                 Real-time example
  -------- ----------------------- -------------------------
  GET      Retrieve data           Get all products
  POST     Create data             Add a new product
  PUT      Replace existing data   Update complete product
  PATCH    Partially update data   Update product price
  DELETE   Delete data             Delete a product

### Example: Product Management Application

``` javascript
// Get all products
GET /api/products

// Add a product
POST /api/products

// Update complete product
PUT /api/products/101

// Update product price
PATCH /api/products/101

// Delete a product
DELETE /api/products/101
```

These operations are commonly called CRUD operations:

-   Create.
-   Read.
-   Update.
-   Delete.

## 3.8 Types of Client--Server Architecture

### 1-Tier Architecture

All application components are located in one system.

Example: A simple standalone desktop application where the interface,
logic and data are all handled locally.

### 2-Tier Architecture

The client directly communicates with the database server.

Example: A desktop application directly connecting to a database.

### 3-Tier Architecture

The application is separated into three layers:

1.  Presentation Layer -- Frontend.
2.  Application Layer -- Backend.
3.  Data Layer -- Database.

**Example using MERN stack:**

  Layer          Technology             Responsibility
  -------------- ---------------------- -------------------------
  Presentation   React.js               User interface
  Application    Node.js + Express.js   Business logic and APIs
  Data           MongoDB                Store application data

**Important:** Most traditional MERN applications follow a three-tier
architecture.

## 3.9 Real-world website use cases

-   **Amazon:** Client requests product details, server retrieves
    product information, database provides the data.
-   **WhatsApp:** Clients exchange messages through backend
    infrastructure and real-time communication services.
-   **Netflix:** The client requests content and services that deliver
    personalized recommendations and video streams.

## 3.10 Interview Questions and Answers

**Q1. What is Client--Server Architecture?**

Client-server architecture is a model in which a client sends requests
to a server, and the server processes those requests and returns
responses. For example, in a MERN application, React acts as the client,
Express and Node.js handle backend processing, and MongoDB stores
application data.

**Q2. What is the difference between a client and a server?**

A client initiates requests and provides the user interface, whereas a
server receives requests, processes business logic and sends responses.

**Q3. Can multiple clients communicate with one server?**

Yes. Multiple clients, such as browsers and mobile applications, can
communicate with the same backend server.

**Q4. Does the client communicate directly with the database?**

In a typical three-tier web application, no. The client communicates
with the backend server, and the backend communicates with the database.
This helps protect database credentials and enforce business rules.

**Q5. What happens if the server goes down?**

Clients may be unable to access services that depend on that server.
They may receive errors such as HTTP 500 or gateway errors, or
experience connection timeouts.

**Q6. What is the difference between HTTP and HTTPS?**

HTTP is a protocol for transferring web data. HTTPS uses TLS to encrypt
communication between the client and server, helping protect data during
transmission.

## 3.11 Important points to remember

-   Client sends requests.
-   Server processes requests.
-   Database stores application data.
-   HTTP defines communication methods and semantics.
-   APIs allow frontend and backend to communicate.
-   Three-tier architecture separates presentation, application and data
    layers.
-   MERN applications commonly use three-tier architecture.

------------------------------------------------------------------------

# 4. Browser Developer Tools (DevTools)

## 4.1 What are Browser DevTools?

**Definition:**

Browser Developer Tools (DevTools) are a set of built-in browser
utilities that help developers inspect, debug, test and analyze web
applications.

**In simple words:**

DevTools help developers understand what is happening inside a website
while it is running in the browser.

Examples of problems DevTools can help investigate:

-   A button is not working.
-   An API is returning an error.
-   CSS styles are not applying.
-   Data is not displaying.
-   Your website is loading slowly.

## 4.2 Why do we use Browser DevTools?

1.  **Debugging:** Identify and fix JavaScript errors.
2.  **Inspecting HTML:** Understand the DOM structure.
3.  **CSS debugging:** Check styles, margins, padding and layouts.
4.  **API debugging:** Monitor frontend-to-backend requests and
    responses.
5.  **Performance analysis:** Identify slow-loading resources.
6.  **Responsive testing:** Check how websites look on mobile, tablet
    and desktop.
7.  **Storage inspection:** View cookies, localStorage and
    sessionStorage.

## 4.3 How to Open Browser DevTools?

### Keyboard shortcuts

  Operating System   Shortcut
  ------------------ ------------------------------
  Windows / Linux    `F12`
  Windows / Linux    `Ctrl + Shift + I`
  Windows / Linux    `Ctrl + Shift + J` (Console)
  Mac                `Cmd + Option + I`

### Right-click method

1.  Open any website.
2.  Right-click anywhere on the webpage.
3.  Select **Inspect**.

### Chrome menu

1.  Click the three dots in Chrome.
2.  Select **More Tools**.
3.  Select **Developer Tools**.

## 4.4 Important DevTools Panels

### A. Elements Panel

**What is it?**

The Elements panel allows developers to inspect and modify the HTML DOM
structure and CSS styles of a webpage.

**Why do we use it?**

-   Inspect HTML elements.
-   Check CSS properties.
-   Debug layout issues.
-   Modify styles temporarily.
-   Inspect parent-child relationships.
-   Check computed styles.

**How does it work?**

Example HTML:

``` html
<div class="container">
  <h1>Hello World</h1>
  <button>Login</button>
</div>
```

When you open the Elements panel, Chrome displays the DOM tree. You can
select the button and inspect its CSS properties.

Example CSS:

``` css
button {
  background-color: blue;
  color: white;
  padding: 10px;
}
```

You can temporarily change the background color to red directly inside
DevTools. The browser immediately reflects the change.

**Real-time analogy:** Think of a house inspection. You inspect
individual rooms, walls, doors and their arrangements to understand the
complete structure of the house. Similarly, the Elements panel allows
you to inspect the structure of a webpage.

**Real-world use case:** Your React application has a button, but the
button is not aligned properly. Using the Elements panel, you can
inspect the parent container, display property, Flexbox settings, margin
and padding, width and height.

*Important:* Changes made in Elements are temporary. They are not
automatically saved to your React project.

### B. Console Panel

**What is it?**

The Console panel displays JavaScript logs, warnings and errors. It also
allows developers to execute JavaScript directly in the browser.

**Why do we use it?**

-   Identify JavaScript errors.
-   Display variable values.
-   Debug application logic.
-   Test JavaScript expressions.
-   Track API errors.

**How does it work?**

Example:

``` javascript
let a = 10;
let b = 20;

console.log(a + b);
```

The Console displays:

``` text
30
```

Now consider an error:

``` javascript
console.log(userName);
```

If `userName` is not declared, the Console displays a `ReferenceError`.

**Real-time analogy:** Think of a doctor's diagnostic report. The report
helps the doctor understand what is happening inside the body.
Similarly, the Console helps developers understand what is happening
inside JavaScript execution.

**Real-world use case:** Suppose your React application is not
displaying user information. You can check:

``` javascript
console.log(users);
```

This helps you understand whether the data is actually available.

Useful console methods:

  Method              Purpose
  ------------------- ------------------------------
  `console.log()`     Display information
  `console.error()`   Display errors
  `console.warn()`    Display warnings
  `console.table()`   Display data in table format
  `console.clear()`   Clear console output

### C. Network Panel

**What is it?**

The Network panel allows developers to monitor all network requests made
by a webpage.

**Why do we use it?**

-   Debug API requests.
-   Check HTTP status codes.
-   Inspect request and response data.
-   Monitor loading time.
-   Identify failed requests.
-   Inspect request headers and payloads.

**How does it work?**

Example API call:

``` javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then(response => response.json())
  .then(data => console.log(data));
```

When you open the Network panel:

1.  Refresh the page.
2.  Select the Fetch/XHR filter.
3.  Find the users API request.
4.  Click the request.
5.  Inspect Headers.
6.  Inspect Response.
7.  Check Status Code and Timing.

Example API request details:

  Field            Example
  ---------------- -----------
  Request URL      `/users`
  Request Method   GET
  Status Code      200 OK
  Resource Type    Fetch
  Response         JSON data

**Real-time analogy:** Think of a courier tracking system. You can see
when the parcel was booked, where it travelled, whether delivery
succeeded and how long it took. Similarly, Network DevTools shows the
journey and result of network requests.

**Real-world use case:** Your React application is displaying an empty
product list. You open Network and find:

``` text
GET /api/products

Status: 500 Internal Server Error
```

Now you know that the request reached a server or intermediary that
returned an internal error. You can investigate the backend logs and API
implementation.

### D. Sources Panel

**What is it?**

The Sources panel allows developers to inspect loaded source files and
debug JavaScript code using breakpoints.

**Why do we use it?**

-   Debug JavaScript execution.
-   Set breakpoints.
-   Execute code line by line.
-   Inspect variable values.
-   Understand function execution.
-   Analyze call stacks.

**How does it work?**

Example:

``` javascript
function calculateTotal(price, quantity) {
  let total = price * quantity;

  return total;
}

calculateTotal(100, 5);
```

To understand how the `total` variable gets its value:

1.  Open Sources.
2.  Locate the JavaScript file.
3.  Click the line number where `total` is calculated.
4.  This creates a breakpoint.
5.  Execute the function.
6.  Browser pauses execution at that line.
7.  Inspect variable values.

**Real-time analogy:** Think of a CCTV camera. Instead of watching an
entire event, you can pause at a specific moment and inspect exactly
what happened. Similarly, breakpoints allow developers to pause
JavaScript execution at a particular line.

**Real-world use case:** Suppose your shopping cart calculates an
incorrect total price. You can set a breakpoint inside the calculation
function and inspect product price, quantity, discount and final total.

### E. Application Panel

**What is it?**

The Application panel allows developers to inspect browser-side storage,
cookies, cache and other application-related resources.

**Why do we use it?**

-   Inspect localStorage.
-   Inspect sessionStorage.
-   View cookies.
-   Debug authentication-related storage.
-   Inspect service workers.
-   Check cached resources.

**How does it work?**

Example:

``` javascript
localStorage.setItem("username", "Vineeth");
```

Open:

**DevTools → Application → Local Storage**

You can see:

  Key        Value
  ---------- ---------
  username   Vineeth

You can also inspect and remove stored values during development.

**Real-time analogy:** Think of a personal locker. You store your
belongings in it and retrieve them whenever needed. Similarly, browser
storage keeps certain information available to web applications.

**Real-world use case:** Suppose your React application remembers the
selected theme.

``` javascript
localStorage.setItem("theme", "dark");
```

When the user refreshes the website, the application can retrieve the
stored theme and restore dark mode.

**Important security point:** Avoid storing sensitive authentication
credentials or session secrets in localStorage when safer alternatives,
such as appropriately configured HttpOnly cookies, are available.

### F. Performance Panel

**What is it?**

The Performance panel helps developers analyze how efficiently a webpage
runs.

**Why do we use it?**

-   Identify slow JavaScript execution.
-   Analyze rendering performance.
-   Identify long-running tasks.
-   Investigate UI freezing.
-   Find performance bottlenecks.

**Real-time analogy:** Think of a vehicle performance test. You measure
speed, fuel consumption and engine performance to identify problems.
Similarly, the Performance panel helps measure webpage execution and
rendering performance.

**Real-world use case:** Your React dashboard takes several seconds to
become interactive. You can record its performance and investigate
expensive JavaScript functions, long tasks, repeated rendering and slow
resource loading.

## 4.5 Important DevTools Panels -- Quick Comparison

  Panel         Main purpose
  ------------- ------------------------------
  Elements      Inspect HTML and CSS
  Console       Debug JavaScript
  Network       Monitor API requests
  Sources       Debug code using breakpoints
  Application   Inspect browser storage
  Performance   Analyze website performance

## 4.6 Practical Real-Time Scenario -- Debugging a MERN Application

Imagine you are working on your StockFlow inventory management
application.

You open the dashboard, but the product list is empty.

Developer debugging workflow:

1.  **Console:** Check whether React or JavaScript is throwing an error.
2.  **Network:** Check whether `GET /api/products` is successful or
    failing.
3.  **Response:** Inspect whether the backend actually returned product
    data.
4.  **Sources:** Set breakpoints in the product fetching function and
    inspect variables.
5.  **Elements:** Check whether the product components are being
    rendered in the DOM.
6.  **Application:** Verify whether authentication-related cookies or
    browser storage are configured as expected.

This is how developers approach debugging in real-world projects.

## 4.7 Interview-ready answers

**Q1. What are Browser Developer Tools?**

Browser Developer Tools are built-in utilities provided by browsers like
Chrome that help developers inspect, debug and analyze web applications.
They are useful for debugging JavaScript, inspecting HTML and CSS,
monitoring API requests, checking browser storage and analyzing website
performance.

**Q2. What is the difference between Console and Network panels?**

The Console panel is mainly used to inspect JavaScript logs, warnings
and errors, whereas the Network panel is used to monitor HTTP requests,
responses, status codes, headers and loading times.

**Q3. What is a breakpoint?**

A breakpoint is a debugging feature that pauses JavaScript execution at
a specific line of code, allowing developers to inspect variables and
understand program execution.

**Q4. How do you debug a failed API request?**

I open the Network panel, select Fetch/XHR, identify the failed API
request and inspect its URL, method, status code, request payload,
response and headers. Based on the error, I investigate the frontend or
backend implementation.

**Q5. What is the difference between localStorage and sessionStorage?**

  -----------------------------------------------------------------------
  Feature                 localStorage            sessionStorage
  ----------------------- ----------------------- -----------------------
  Lifetime                Persists until cleared  Usually until the tab
                                                  session ends

  Storage scope           Same origin             Same origin and tab
                                                  session

  Capacity                Browser-dependent,      Browser-dependent,
                          commonly around 5 MB    commonly around 5 MB

  Survives refresh        Yes                     Yes

  Shared across tabs      Generally yes           No, separate tab
                                                  sessions
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 5. Day 1 -- Final Revision

## 5.1 Topics covered

1.  Introduction to Web Fundamentals.
2.  Static vs Dynamic Websites.
3.  Client--Server Architecture.
4.  Browser Developer Tools.

## 5.2 Quick revision table

  -----------------------------------------------------------------------
  Topic                               Key concept
  ----------------------------------- -----------------------------------
  Web Fundamentals                    Basic concepts and technologies
                                      behind websites and web
                                      applications

  HTML                                Structure of a webpage

  CSS                                 Appearance and styling

  JavaScript                          Behaviour and interactivity

  Static Website                      Predefined content

  Dynamic Website                     Content generated or updated using
                                      data and application logic

  Client                              Sends requests

  Server                              Processes requests and sends
                                      responses

  Database                            Stores application data

  DNS                                 Resolves domain names into IP
                                      addresses

  HTTP                                Protocol for web communication

  GET                                 Retrieve data

  POST                                Create data

  PUT                                 Replace existing data

  PATCH                               Partially update data

  DELETE                              Delete data

  Elements                            Inspect HTML and CSS

  Console                             Debug JavaScript

  Network                             Monitor requests and responses

  Sources                             Debug code using breakpoints

  Application                         Inspect browser storage

  Performance                         Analyze website performance
  -----------------------------------------------------------------------

## 5.3 Day 1 self-assessment checklist

Use this checklist to decide whether you are ready to move to Day 2.

-   [ ] I can explain Web Fundamentals in my own words.
-   [ ] I can explain the roles of HTML, CSS and JavaScript.
-   [ ] I can explain how a browser loads a website.
-   [ ] I understand DNS resolution at a basic level.
-   [ ] I can differentiate static and dynamic websites.
-   [ ] I can explain client-server architecture.
-   [ ] I understand the request-response cycle.
-   [ ] I can explain HTTP methods: GET, POST, PUT, PATCH and DELETE.
-   [ ] I understand one-tier, two-tier and three-tier architecture.
-   [ ] I can open Chrome DevTools.
-   [ ] I can inspect HTML and CSS using Elements.
-   [ ] I can identify JavaScript errors using Console.
-   [ ] I can debug API requests using Network.
-   [ ] I understand breakpoints in Sources.
-   [ ] I can inspect browser storage using Application.
-   [ ] I understand the basic purpose of Performance.

------------------------------------------------------------------------

## Learning Reminder

Don't just memorize definitions. Understand the concept, connect it with
real-world applications, and learn to explain it confidently in an
interview.

**For every upcoming technical topic, continue using this learning
structure:**

1.  What is it?
2.  Why do we use it?
3.  How does it work?
4.  Real-time analogy.
5.  Real-world website use cases.
6.  Interview-ready answer.
7.  Practical example.
8.  Interview questions.
