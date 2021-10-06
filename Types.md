# Types
## Type -  Easy way to refer to the different properties & functions that a value has.

Every value in typescript has a type. `interface` is used to define new type.

* Primitive types: string, number, symbol, boolean, void, null, undefined
* Object types: functions, classes, arrays, objects ( The reason it's separated is because Object types can be manipulated into think it's another type. Why? Explained later in the course...)

Plain JavaScript is dynamically typed. Using types helps with error checking before compilation and helps others better understand the code.

## How do we define what type a value is?
* Type annotations

`const apples: number = 5;`
```
// Object literal - kind of like defining a Type inline.
let point: {x: number; y: number} = {
    x: 10,
    y: 20
}
```

* Type inference
