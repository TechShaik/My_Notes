Typescript

&nbsp;

TypeScript is a superset(means every valid JS code is also valid TS code) of JavaScript developed by Microsoft that adds static typing, interfaces, enums, and advanced tooling to JavaScript. It compiles (or "transpiles") down to plain JavaScript, so it can run anywhere JS runs (browser, Node.js, etc.).



1.allows to use JavaScript.

2.allows to use strict types

3.support modern features



Types:



1.once a variable is assigned your cant change it with another type data.

2\. you can only reassign with same data.

3\. we can pass input and its type to avoid errors.



1\. String

let firstName: string = "Shaik";

let greeting: string = `Hello, ${firstName}`;

console.log(greeting);  // Hello, Shaik



🟦 2. Number

let age: number = 25;

let price: number = 99.99;



🟦 3. Boolean

let isActive: boolean = true;

let isCompleted: boolean = false;



🟦 4. Any (❌ avoid if possible)



Can hold any type (removes safety).



let random: any = "Hello";

random = 10;    // valid, but unsafe



🟦 5. Array

let numbers: number\[] = \[1, 2, 3, 4];

let names: string\[] = \["Ali", "Ravi", "John"];



🟦 6. Tuple



Fixed-length array with specific types.



let person: \[string, number] = \["Shaik", 25];



🟦 7. Enum



For fixed set of values.



enum Direction {

&nbsp; Up,

&nbsp; Down,

&nbsp; Left,

&nbsp; Right

}



let move: Direction = Direction.Up;

console.log(move); // 0 (by default starts from 0)



🟦 8. Union



Variable can have multiple types.



let value: string | number;

value = "Hello";

value = 123;   // ✅ both valid



🟦 9. Void



Used in functions that don’t return anything.



function logMessage(msg: string): void {

&nbsp; console.log(msg);

}



🟦 10. Never



For functions that never return (e.g., errors, infinite loop).



function throwError(message: string): never {

&nbsp; throw new Error(message);

}



used to throw error



Functions in TypeScript



Functions in TS are similar to JS, but here we can add types to parameters and return values.



1️⃣ Function with parameter \& return type

function add(a: number, b: number): number {

&nbsp; return a + b;

}



console.log(add(5, 10)); // ✅ 15



2️⃣ Function with void return

function greet(name: string): void {

&nbsp; console.log(`Hello, ${name}`);

}

greet("Shaik"); // ✅ Hello, Shaik



Interfaces \& Type Aliases



1️⃣ Interfaces

interface Person {

&nbsp; name: string;

&nbsp; age: number;

&nbsp; isStudent?: boolean; // optional property

}



const user: Person = {

&nbsp; name: "Shaik",

&nbsp; age: 25,

};



2️⃣ Type Aliases

type Employee = {

&nbsp; id: number;

&nbsp; role: string;

};



const emp: Employee = {

&nbsp; id: 101,

&nbsp; role: "Developer",

};



⚡ Difference:



interface is mainly for objects/classes



type can be used for objects, primitives, unions, tuples, etc.



3️⃣ Extending Interfaces

interface Person {

&nbsp; name: string;

&nbsp; age: number;

}



interface Employee extends Person {

&nbsp; employeeId: number;

}



const emp1: Employee = {

&nbsp; name: "Shaik",

&nbsp; age: 25,

&nbsp; employeeId: 1001,

};



4️⃣ Interfaces in Functions

interface Product {

&nbsp; id: number;

&nbsp; name: string;

&nbsp; price: number;

}



function printProduct(p: Product): void {

&nbsp; console.log(`${p.name} costs $${p.price}`);

}



printProduct({ id: 1, name: "Laptop", price: 50000 });



Generics



Generics allow us to write reusable and type-safe code.

Instead of fixing a type, we make it dynamic but still maintain type safety.



1️⃣ Without Generics

function identity(arg: any): any {

&nbsp; return arg;

}



console.log(identity(5));       // number but TS treats as 'any'

console.log(identity("Hello")); // string but TS treats as 'any'



2️⃣With Generics

function identity<T>(arg: T): T {

&nbsp; return arg;

}



console.log(identity<number>(10));  // number

console.log(identity<string>("Hi")); // string

