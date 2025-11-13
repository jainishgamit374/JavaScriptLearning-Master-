<!-- 📦 Chapter 1: Variables & Declarations -->

🧠 What are Variables?

-> Variable ek container hota hai jo data store karta hai, jise hum declare karte hain.
-> Hum variables ko 3 tariko se declare kar sakte hain: var, let, aur const.
   - var: ye purane JavaScript me use hota tha (ES5 ya usse pehle).
   - let: ye naya JavaScript (ES6) ka part hai.
   - const: ye bhi naya JavaScript (ES6) ka part hai.

-> Zyada tar hum let ya const ka use karte hain, kyunki ye modern JavaScript (ES6) mein recommended hai.

var a; // This is called declaration.
var b = 2; // This is called declaration and initializ.

>> var ko hum function ke bahar bhi use kar sakte hain (global , functional scope),var ke value ko hum badal sakte hain. 
>> let ki value ko hum badal sakte hain, lekin const ki value ko declare hone ke baad change nahi kar sakte , aur let and const
block scoped variable hai.

Examples:

var a = 12;
let b = 34;
const c = 56;


📙 Reassignmet, redeclaration

 > Reassignment:

- var a = 23;
 a = 54; // Reassignment is possible in var

- let b = 23;
 b = 54; // Reassignment is possible in let

- const c = 23;
 c = 54; // Reassignment is not possible in const

 > redeclaration:

- var a = 23;
 var a = 54; // redeclaration is possible in var

- let b = 23;
 let b = 54; // redeclaration is not possible in let

- const c = 23;
 const c = 54; // redeclaration is not possible in const


💀 Temporal Dead Zone (TDZ)

>> Temporal Dead Zone (TDZ) wo area hota hai jahan par JavaScript ko pata hota hai ki variable exist karta hai, 
lekin aap us variable ko tab tak access nahi kar sakte jab tak uski declaration line nahi aa jati. 
Ye sirf let aur const ke liye hota hai.

>> var par TDZ ka effect nahi hota. var ko aap uski declaration se pehle bhi access kar sakte hain, 
par tab value undefined milti hai (hoisting ke wajah se).

console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 23;


🧩 Hoisting impact per type

 >> Hoisting ek concept hai jahan js mein banaana ha to wo variable ko do hisso devide karta hai. and uska declare part upar chala jaata hai and uska initialization part downar chala jaata hai.

 <!-- BTS -->

// var a;         // Declaration is hoisted
// console.log(a) // undefined (because of hoisting)
// a = 12;        // Initialization

>> Teeno variables (var, let, const) hoist hote hain.

-> var hoist hota hai aur uski value hoisting mein undefined set hoti hai.

-> let aur const hoist toh hote hain, lekin unke liye value set nahi hoti; agar aap access karne ki koshish karein toh ReferenceError aata hai (TDZ ki wajah se).


 - var -> hoist -> undefine
 - let -> hoist -> X
 - const -> hoist -> X



