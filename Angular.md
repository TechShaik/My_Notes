Angular is a TypeScript-based (a superset of JavaScript) front-end framework developed by Google for building Single Page Applications (SPAs).

Core concept: Component-based architecture (everything in Angular is a component).

Features
Component-based architecture
Two-way data binding
Dependency Injection
Routing
Reactive Forms
RxJS support

A Component is the basic building block of Angular application.

Single Page Application (SPA)?

A SPA loads a single HTML page and dynamically updates content without refreshing the entire page.

Data binding :
 
  Data binding in Angular is essentially a way to establish a connection between the application's data and the UI components. It involves binding properties of components (such as input fields, labels, etc.) to data sources, like variables or models, so that changes in one automatically reflect in the other.

Types of Data Binding
Angular allows both One-way and Two-way Data Binding. We will study both of them in detail in the below section.

 One-Way Binding:

In one-way binding, data flows in a single direction, either from the component to the view (interpolation or property binding) or from the view to the component (event binding).

1. Interpolation
This involves displaying component data in the view by enclosing the property or expression in double curly braces, like {{ data }}. Angular automatically updates the view whenever the underlying data changes.

2. Property Binding
This is achieved by using square brackets to bind a property of an HTML element to a component property. For instance, [property]="data" binds the value of the component's "data" property to the HTML element's property.

3. Event Binding
This allows the view to communicate changes back to the component when an event occurs, such as a button click or input change. Event binding is denoted by parentheses, like (event)="handler()".

Two way binding :

Two-way data binding gives you a way to share data between view to source and vice versa simultaneously. When we bind data using two-way data binding the view and source are in sync and updated data accordingly.

Two-way data binding uses the "ngModel" directive to bind the data and we need to import the Forms Module to use it otherwise it will throw an error.

1.ngModel 2.ngClass 3.ngStyle
--------------------------------------------------------------------------------------------------------------------------

DIRECTIVES

ngIf
<div *ngIf="isLoggedIn">
 Welcome
</div>

ngFor
<li *ngFor="let emp of employees">
 {{emp}}
</li>

ngSwitch
<div [ngSwitch]="role">
 <p *ngSwitchCase="'Admin'">Admin</p>
</div>

SIGNALS

It is a reactive primitive that offer the granular tracking of state changes.

1.Writable signals
2.Computed signals
3.Effects

--------------------------------------------------------------------------------------------------------------------------
PIPES

Pipes in Angular are functions that transform displayed data in the template.
They are used to format or transform values before presenting them to the user.

Data formatting in templates (e.g., date, currency).

{{name | uppercase}}  {{salary | currency:'INR'}}

✅ Cleaner HTML templates (no complex logic).

✅ Reusability (same transformation across components).

--------------------------------------------------------------------------------------------------------------------------

SERVICES:

Used for business logic and API calls.

@Injectable({
 providedIn:'root'
})
export class EmployeeService{
}

DEPENDENCY INJECTION (DI):

Dependency Injection (DI) is a design pattern used in Angular to provide components, services, or objects with the dependencies they need, rather than creating them directly.
Angular automatically creates objects and injects dependencies.

It makes applications modular, testable, and maintainable.

create service : ng g s <service name>

service must have @Injectable

add in providers in app.module.ts

create object and use using constructor.

Benefits:

Loose Coupling
Reusability
Testability

-------------------------------------------------------------------------------------------------------------------------

API integration / ROUTNIG:

To integrate a REST API in Angular, you use the HttpClient module. Here's a complete step-by-step guide:

1.Import HttpClientModule in app.module.ts

2.In service file add http client in parameter.

3.Create method and use observable any component having access to that service will get data and subscribe to that function.

4.In Component file create ngOnInit() with subscribe to get data and assign it to certain variable.

5.Call that variable in html page.

------------------------------------------------------------------------------------------------------------------------------

Type Checking :

1. create an interface instead of returning any with export keyword.

--------------------------------------------------------------------------------------------------------------------------
Component Communication : 

1. create a component with cmd - ng g c component/<name>

2.add TaskComponent in module file.

@Input decorator (Custom property binding)

---------------------------------------------------------------------------------------------------------------------------

Module & NgModule: 

An Angular Module is a container for related components, directives, pipes, and services. It helps group features logically and manage dependencies.

NgModule is a decorator (@NgModule) that turns a plain TypeScript class into an Angular module.

1.every application needs atleast one module file.

2.we cannot use any component etc without declaring in ngModule file.

---------------------------------------------------------------------------------------------------------------------------

In Angular, lifecycle hooks are special methods that are invoked when a component is invoked, instantiated, destroyed.Hooks execute at specific stages of a component lifecycle.

Hook	Purpose
ngOnChanges()	        Called when an input-bound property changes.
ngOnInit()          	Called once after the first ngOnChanges()—used for 				initialization.
ngDoCheck()		Detect and act upon changes that Angular can't or doesn't 			detect.
ngAfterContentInit()	Called after content (ng-content) has been projected into 			view.
ngAfterContentChecked()	Called every time the projected content is checked.
ngAfterViewInit()	Called after the component’s view and child views are 				initialized.
ngAfterViewChecked()	Called every time the view (and child views) have been 				checked.
ngOnDestroy()		Called just before the component is destroyed. Cleanup 				here.

-----------------------------------------------------------------------------------------------------------------------------
FORMS:

Template-Driven Forms:Form logic is defined mainly in the HTML template.Created automatically by Angular.

Reactive Forms: Form logic is defined in the TypeScript component.Created explicitly in the component.
-----------------------------------------------------------------------------------------------------------------------------

RxJS

RxJS (Reactive Extensions for JavaScript) is a library used for reactive programming with Observables. It helps handle asynchronous data streams such as API calls, user events, form changes, WebSocket's, and timers.
Observable : It is wrapper around the asynchronous data. We use observable to handle the asynchronous data.

JavaScript is a single thread programming language. We have to wait until it complete the first thread.

we can handle using both promise and observable.

1.promise cant work with streaming data if any error occurs.
2.promise only works when no one using code.

An Observable is a stream of data that can emit:

one value,

multiple values, or

no value at all — over time

1.to emit data use next 
2.to emit error use error
3.to give complete signal use complete


of() is an operator that converts its arguments into an Observable emitting those values in sequence, then completes.

from() is another RxJS creation operator that converts:

arrays, strings, promises, iterables, async functions...into an observable stream.

------------------------------------------------------------------------------------------------------------------------------

Async and Await :

when we want to make code readable and simple and want to work with try and catch we use async & await with promises.

The firstValueFrom() function is provided by RxJS and is used to:

🔄 Convert an Observable into a Promise, resolving with the first emitted value.

------------------------------------------------------------------------------------------------------------------------------

Subjects in RxJs:

A subject is a special type of Observable that allows values to be multicast to many observers. Subjects are like event emitters.
simply used for cross component communication.


Commands :

new project : ng new <application-name>

start : ng serve or npm start run 

generate pipes : ng generate pipe <pipe-name>
---------------------------------------------------------------------------------------------------------------------------------

45 questions are a lot to answer properly in a single message. For interviews, it's more useful to learn them in batches with detailed answers.

Angular Interview Questions Roadmap

Level 1: Basic (Q1–Q15)
What is Angular?
What are the features of Angular?
What is SPA?
What is TypeScript and why Angular uses it?
What is a Component?
What is a Module?
What is Data Binding?
Explain Interpolation.
Explain Property Binding.
Explain Event Binding.
Explain Two-Way Data Binding.
What are Directives?
Difference between Structural and Attribute Directives.
What are Pipes?
What is Dependency Injection?

Level 2: Intermediate (Q16–Q30)
What is a Service?
Why are Services used?
What are Lifecycle Hooks?
Difference between Constructor and ngOnInit.
What is Routing?
What is RouterOutlet?
What is Lazy Loading?
What are Route Guards?
What is ViewChild?
What are Template Driven Forms?
What are Reactive Forms?
Difference between Template Driven and Reactive Forms.
What is HttpClient?
What is an Observable?
Difference between Observable and Promise.

Level 3: Advanced (Q31–Q45)
What is RxJS?
What is Subject?
Difference between Subject and BehaviorSubject.
What is switchMap?
Difference between switchMap and mergeMap.
What are HTTP Interceptors?
What is Change Detection?
What is OnPush Change Detection?
What are Standalone Components?
What are Signals?
Difference between Signals and Observables.
What is SSR?
What is Hydration?
What is NgRx?
Explain Angular Architecture.



Q1. What is Angular?

Angular is a TypeScript-based front-end framework developed by Google for building dynamic Single Page Applications (SPAs).

Features

Component-based architecture
Dependency Injection
Routing
Forms handling
RxJS integration
Server-Side Rendering
Signals
Q2. What are the features of Angular?
Component-based architecture
Two-way data binding
Dependency Injection
Routing
Directives
Pipes
Reactive Forms
RxJS support
Lazy Loading
SSR
Q3. What is SPA?

SPA (Single Page Application) loads a single HTML page and updates content dynamically without full page refreshes.

Advantages

Faster navigation
Better user experience
Reduced server load

Examples

Gmail
Google Drive
Q4. What is TypeScript and why Angular uses it?

TypeScript is a superset of JavaScript that adds:

Static typing
Interfaces
Classes
Generics
Decorators

Why Angular uses it

Better code quality
Compile-time error checking
Improved IDE support
Easier maintenance
Q5. What is a Component?

A Component is the basic building block of Angular responsible for controlling a portion of the UI.

@Component({
 selector:'app-user',
 templateUrl:'user.component.html'
})
export class UserComponent{}

Each component consists of:

HTML Template
TypeScript Class
CSS Styles
Q6. What is a Module?

A Module organizes Angular features into logical units.

@NgModule({
 declarations:[AppComponent]
})
export class AppModule{}

Types

Root Module
Feature Module
Shared Module
Core Module
Q7. What is Data Binding?

Data Binding is communication between Component and Template.

Types:

Type	Direction
Interpolation	Component → View
Property Binding	Component → View
Event Binding	View → Component
Two-Way Binding	Both Directions
Q8. Explain Interpolation.

Used to display component data in HTML.

<h1>{{name}}</h1>
name="Shaik";

Output:

Shaik
Q9. Explain Property Binding.

Used to bind component values to HTML element properties.

<img [src]="imageUrl">
imageUrl='logo.png';
Q10. Explain Event Binding.

Used to respond to user actions.

<button (click)="save()">
 Save
</button>
save(){
 console.log("Saved");
}
Q11. Explain Two-Way Data Binding.

Synchronizes UI and Component automatically.

<input [(ngModel)]="name">

Whenever input changes, component variable changes automatically.

Q12. What are Directives?

Directives modify DOM behavior.

Types:

Component Directives
Structural Directives
Attribute Directives

Examples:

*ngIf
*ngFor
ngClass
Q13. Difference between Structural and Attribute Directives?
Structural	Attribute
Changes DOM structure	Changes appearance
Adds/removes elements	Modifies existing elements
*ngIf	ngClass
*ngFor	ngStyle

Example:

<div *ngIf="show">
 Hello
</div>
<div [ngClass]="'active'">
 Hello
</div>
Q14. What are Pipes?

Pipes transform data before displaying.

{{name | uppercase}}

Built-in Pipes:

uppercase
lowercase
date
currency
percent

Custom Pipe:

@Pipe({
 name:'reverse'
})
Q15. What is Dependency Injection?

Dependency Injection is a design pattern where Angular automatically creates and injects required objects.

constructor(private userService:UserService){}

Advantages

Loose coupling
Reusability
Easier testing

These first 15 questions cover almost every fresher Angular interview. The next set (Q16–Q30) covers Services, Lifecycle Hooks, Routing, Forms, HttpClient, and Observables, which are common for 1–3 years experience interviews. The final set (Q31–Q45) covers RxJS, Interceptors, Signals, SSR, Hydration, Change Detection, and NgRx, which are frequently asked for 3–5+ years experience roles.







