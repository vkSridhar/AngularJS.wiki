Welcome to the AngularJS wiki!
MVC – Single page (SPA) Architecture 1.0
Technologies: AngularJS, Bootstrap, Typescript, MVC, Entity framework
 
The above diagram outlines high level data flow architecture of different layers in a typical Single page application


Core front end framework Components:
•	Asp.net MVC
•	AngularJS
•	Typescript
•	UI Bootstrap
•	Bootstrap
•	jquery

1.	Asp.net MVC – The ASP.NET MVC is a web application framework developed by Microsoft, which implements the model–view–controller (MVC) pattern.
2.	AngularJS – AngularJS is a structural framework for dynamic web apps from Google. It lets you use HTML as your template language and lets you extend HTML's syntax to express your application's components clearly and neatly. Angular's data binding and dependency injection eliminate much of the code you would otherwise have to write.
3.	Typescript -TypeScript is a free and open source programming language developed and maintained by Microsoft. It is a strict superset of JavaScript, and adds optional static typing and class-based object-oriented programming to the language. It has a great support for EcmaScript 6 specifications.
4.	UI Bootstrap - This is a JavaScript Library that is used for enhancing features used in projects using both - Bootstrap + Angular. It synchronized between them regarding pagination and other stuff. It has several controls like Tabs, modal dialogs, Accordion, progress bar, tooltip. Etc.  It is useful for projects primarily using Angular.
5.	Bootstrap - It is a powerful front-end (CSS, JS) framework for faster and easier web development. It contains HTML and CSS-based design templates for typography, forms, buttons, navigation and other interface components, as well as optional JavaScript extensions. It is compatible with all browsers from mobile to desktop platform. Since version 2.0 it also supports responsive design. This means the layout of web pages adjusts dynamically, taking into account the characteristics of the device used (PC, tablet, mobile phone). Its open source and it is hosted on GitHub.
6.	JQuery - jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers. 


Project solution and folder structure:
 

 
•	Angular controllers
•	HTML view Templates
•	Asp.net MVC controllers

1.	Angular Controllers:
AngularJS controllers control the data of AngularJS applications.
AngularJS controllers are regular JavaScript Objects.
The role of controllers in Angular is to expose data to our view via $scope, and to add functions to $scope that contain business logic to enhance view behavior. Presentation logic should remain within views and directives.
AngularJS controllers are written in Typescript.
2.	HTML view Templates:
In Angular, templates are written with HTML that contains Angular-specific elements and attributes. Angular combines the template with information from the model and controller to render the dynamic view that a user sees in the browser.
These are the types of Angular elements and attributes you can use:
•	Directive — An attribute or element that augments an existing DOM element or represents a reusable DOM component.
•	Markup — The double curly brace notation {{ }} to bind expressions to elements is built-in Angular markup.
•	Filter — Formats data for display.
•	Form controls — Validates user input.

3.	Asp.net MVC Controllers:
The ASP.NET MVC framework maps URLs to classes that are referred to as controllers. Controllers process incoming requests, handle user input and interactions, and execute appropriate application logic. A controller class typically calls a separate view component to generate the HTML markup for the request.





Angular\Typescript Controllers:
 
HTML View Templates:
 
Asp.net MVC controllers:
 
Asp.net MVC views:
 
Rendering view using ng-view in Index.cshtml 
 








Creating Angular Module and Defining Routes.
 

Creating Modal dialogs
 
  
