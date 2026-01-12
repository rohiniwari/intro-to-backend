Q1. Role of Frontend (FE)

The Frontend (FE) is the part of a web application that users can see and interact with directly. It runs in the user’s browser and focuses on experience, design, and interaction.

![Frontend Color Scheme](https://www.softkraft.co/uploads/blog/web-application-designs/color-scheme.png)

![Frontend Design](https://images.openai.com/thumbnails/url/XfubiXicu5mVUVJSUGylr5-al1xUWVCSmqJbkpRnoJdeXJJYkpmsl5yfq5-Zm5ieWmxfaAuUsXL0S7F0Tw7Orix3zyzLyrZw1fXKLfCpyMoPdfRLdLfICsh28_Jy9i_2ys_JLjewzMgv8HZML8jKUisGAJxMJ1Q)

1. User Interface

Frontend is responsible for building the visual layout of the application.
This includes buttons, forms, text, images, colors, fonts, and page structure.
Its goal is to make the application easy to understand and visually clear.

2. User Interaction

Frontend handles all user actions such as:

Clicking buttons

Filling forms

Scrolling pages

Typing input

It reacts to these actions using JavaScript and updates the screen without reloading the page whenever possible.

3. Communication with Backend

Frontend sends requests to the backend to:

Fetch data (example: product list)

Send user input (example: login form)

Receive responses (success, error, data)

This communication usually happens through APIs using HTTP methods like GET and POST.

Q2. Role of Backend (BE)

The Backend (BE) works behind the scenes. Users do not see it directly, but it is responsible for logic, data, and security.

![Backend Architecture](https://miro.medium.com/0%2AA1QeFh9TAzX43Jud.png)

![Web App Layers](https://www.zealousys.com/wp-content/uploads/2024/01/Layers-of-Web-App-Architecture.webp)

1. Server-Side Processing

Backend receives requests from the frontend and processes them.
Examples:

Checking login credentials

Calculating total price

Applying rules and conditions

It decides what should happen after a request is received.

2. Database Handling

Backend connects to databases to:

Store data (users, orders, products)

Retrieve data

Update or delete records

The frontend never talks directly to the database. Backend acts as the middle layer.

3. Security and Authentication

Backend protects the application by:

Verifying usernames and passwords

Managing user sessions or tokens

Restricting access based on roles (admin, user)

Sensitive logic and data are always kept on the backend for safety.

Q3. Business Logic

Business Logic is the set of rules that defines how an application behaves according to real-world requirements.
It decides what is allowed, what is not allowed, and how data should be processed.

Business logic usually lives in the backend.

Real-World Examples

E-commerce Website

If cart total is above ₹1000, apply 10% discount

If product stock is 0, disable “Buy” button

Allow returns only within 7 days

Banking Application

Minimum balance must be ₹2000

Transfer amount cannot exceed daily limit

Interest calculation based on account type

Food Delivery App

Order allowed only within serviceable area

Delivery charge depends on distance

Cancel option disabled after food is prepared

Business logic ensures the app works like a real business, not just a website.

Q4. Client–Server Model

The Client–Server Model explains how web applications work using two main parties.

![Client-Server Model Diagram](https://substackcdn.com/image/fetch/%24s_%21g3db%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4a38175b-11e8-40ae-879c-ab3ce2027089_2008x1252.png)

![Request and Response Cycle](https://media.geeksforgeeks.org/wp-content/uploads/20250705152348042640/Request-and-Response-Cycle.webp)

1. Who is the Client

The client is the user’s device or browser (Chrome, Edge, mobile app).
It:

Sends requests

Displays responses

Handles UI and interaction

2. Who is the Server

The server is a remote computer that:

Receives client requests

Processes logic

Sends back responses

3. How Communication Happens

Client sends a request (example: login)

Server processes the request

Server sends a response (success or error)

Client updates the screen

Communication happens over the internet using HTTP/HTTPS.

Q5. Three-Tier Architecture

3-Tier Architecture divides a web application into three separate layers.
Each layer has a clear responsibility.

![Three-Tier Application](https://vfunction.com/wp-content/uploads/2024/05/blog-3-tier-application.webp)

![Architecture Layers](https://blog.infodiagram.com/wp-content/uploads/2019/05/layers_1-1024x595.png)

1. Presentation Layer

This is the Frontend

Displays UI

Takes user input

Example: HTML, CSS, JavaScript, React

2. Application (Business) Layer

Contains business logic

Processes requests

Applies rules

Example: Node.js, Java, Python

3. Data Layer

Manages the database

Stores and retrieves data

Example: MySQL, MongoDB

Why This Architecture Is Used

Better organization

Easier maintenance

Improved security

Scales well for large applications

Q6. JavaScript as a Backend Language

JavaScript is widely used on the backend because of its speed, flexibility, and ecosystem.

1. Performance

JavaScript runs on a non-blocking, event-driven model.
This makes it efficient for handling many requests at the same time, especially for real-time apps.

2. Ecosystem

JavaScript has a huge ecosystem:

Millions of libraries

Fast development

Same language for frontend and backend

Developers can work more efficiently using one language everywhere.

3. Popular Backend Frameworks

Some popular JavaScript backend frameworks are:

Express.js

NestJS

Fastify

They help build APIs, handle routes, manage middleware, and connect databases easily.

JavaScript backend is commonly used for:

REST APIs

Real-time apps

Microservices