// Datatypes declaration in Typescript.

// There are two ways to declared typescript.......

// 1.Typescript inference

let a="roshan"

// 2.Typescript annotation

let b:number=25;

// Different datatypes in Typescript

// 1.Number

let c:number=26;

// 2.String

let str:string="roshan"

// 3.Boolean

let x:boolean=true;

// 4.undefined

let z:undefined=undefined;

// 5.null

let k:null=null;

//Union operator

let q:number|string="roshan"

//6.Array

let w:number\[]=\[5,3,4]

let e:(number|string)\[]=\[5,3,"raj"]

//7.tuple

let r:\[number,string,number]=\[5,"raj",8]

// 8. enum

enum days{

    sunday,

    monday,

    tuesday

}

 console.log(days.monday)

//  or

enum values{

    a=25,

    b,

    c

}

// 9. Any

let t:any=true;

t="raj"

t=26;

t=\[25,347]

// functions

// Write a function which accepts your name and returns number of characters in it .

function myname(i: string): number

{

    return i.length;

}

myname ("roshan")

// 10.Void

function display():void

{

    console.log("hello world")

}

// 11. never

function display2():never

{

    throw new Error("my error")

}

// 12.type Alias

type prasad=number|string

let j:prasad=2798

// next example

type myobj={

    name:string,

    age ?:number

}

let n:myobj={

    name:"raj",

    age:25,

}

let o:myobj={

    name:"roshan"

}

// here we cant give the age bcz ? is alloted there

// Create a user defined datatypes (type alias) that defines employee id, name and salary

type emp={

    eid: number,

    ename:string,

    salary:number

}

let h:emp={eid:4, ename:"raj",salary:2500}

//Same code in javascript

"use strict";

// Datatypes declaration;

// There are two ways to declared typescript.......

// 1.Typescript inference

let a = "roshan";

// 2.Typescript annotation

let b = 25;

// Different datatypes in Typescript

// 1.Number

let c = 26;

// 2.String

let str = "roshan";

// 3.Boolean

let x = true;

// 4.undefined

let z = undefined;

// 5.null

let k = null;

//Union operator

let q = "roshan";

//6.Array

let w = \[5, 3, 4];

let e = \[5, 3, "raj"];

//7.tuple

let r = \[5, "raj", 8];

// 8. enum

var days;

(function (days) {

    days\[days\["sunday"] = 0] = "sunday";

    days\[days\["monday"] = 1] = "monday";

    days\[days\["tuesday"] = 2] = "tuesday";

})(days || (days = {}));

console.log(days.monday);

//  or

var values;

(function (values) {

    values\[values\["a"] = 25] = "a";

    values\[values\["b"] = 26] = "b";

    values\[values\["c"] = 27] = "c";

})(values || (values = {}));

// 9. Any

let t = true;

t = "raj";

t = 26;

t = \[25, 347];

// functions

// Write a function which accepts your name and returns number of characters in it .

function myname(i) {

    return i.length;

}

myname("roshan");

// 10.Void

function display() {

    console.log("hello world");

}

// 11. never

function display2() {

    throw new Error("my error");

}

let j = 2798;

let n = {

    name: "raj",

    age: 25,

};

let o = {

    name: "roshan"

};

let h = { eid: 4, ename: "raj", salary: 2500 };

