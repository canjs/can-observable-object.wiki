- [can-type](#can-type)
- [new ExtendedDefineClass](#new-extendeddefineclass-keystring-any-)
- [new DefineClass](#new-defineclassobject-keystring-any-)
- [DefineClass seal](#seal)
- [DefineClass defaults](#defaults)
- [DefineClass PropDefinitions](#propdefinitions)
- [DefineClass PropDefinition](#propdefinition)
- Other Types
  - [Reflect](#reflect)
  - [TypeObject](#typeobject)
  - [ConstructorFunction](#constructorfunction)

## Big Example 

The following example shows most of the possibilities:

```js
import {DefineClass, type} from "can/ecosystem";

MyExampleType extends DefineClass {
  static define = {

  }

  get property(){}
  set property(){}

  method(){}
}
```

## Packages, modules and exports

Currently, we are going to release the following packages with associated exports and named `can/ecosystem` exports:

- `can-define-class` exports the `DefineClass` constructor. 
  `import {DefineClass} from "can/ecosystem"`
- `can-define-array` exports the `DefineArray` constructor.
  `import {DefineArray} from "can/ecosystem"`
- `can-stache-define-element` exports the `StacheDefineElement` constructor.
  `import {StacheDefineElement} from "can/ecosystem"`
-  `can-type` exports an object of properties and methods. 
  `import {type} from "can/ecosystem"`

Issues:
- [Are these the right packages?](https://github.com/canjs/can-define-class/issues/55)
- [Should define-class have a single export](https://github.com/canjs/can-define-class/issues/46)
- [DefineArray package name](https://github.com/canjs/can-define-class/issues/25)
- Does DefineArray inherit from Array? If it does, there will be bugs due check to Array.isArray assuming non observable.
  - DefineArray overwrites array methods so events will fire. This is why an Array type is needed.
  - A proxy version of DefineArray is very useful / important. However, is this incompatible with `class`?
- Is there a "version locking problem" with having can-define-class and can-define-list?  cc @kevin 




## can-type

This is an improved `can-data-types`.  3.0 had a `can-types`.

Examples:

```js
age: types.maybe(Number), //-> {[can.new](), schema: {type:"or", values: [Number, null]}}
age: types.convert(Number), //-> {[can.new]()}
    ALTERNATES:
    types.coerce(Number)

age: types.maybeConvert(Number),
    ALTERNATES:
    age: types.loose(Number)

age: types.check(Number)
    ALTERNATES:
    age: types.strict(Number)


age: types.any 
    - not "*"
```

Issues:

- [Should this be kept in can-data-types]
- [Naming of the type functions](https://github.com/canjs/can-data-types/issues/14)
- Recursive / Hungry types 
- Should we check in production? __No__.


### `type.maybe( type: ConstructorFunction | TypeObject | ReturnTypeFunction ): TypeObject`

This converts a type `Type` to allow null and undefined.

Params:
- `type` - A constructor function or `TypeObject`

Returns:
- A `TypeObject`

### `type.convert( type: ConstructorFunction | ReturnTypeFunction ): TypeObject`

Issues:

- Can this be made to take a `TypeObject`?

### `type.maybeConvert( type: ConstructorFunction | TypeObject | ReturnTypeFunction): TypeObject`

Issues:

- Can this be made to take a `TypeObject`?

### `type.check( type: ConstructorFunction | TypeObject | ReturnTypeFunction): TypeObject`

This will return a type that will throw if `can.new` is called with value that is not already the right 
type.

```js
canReflect.new( type.check(String), 1 ) //-> throws
```

### `type.any: TypeObject`

A type that allows anything to be set.

```js
canReflect.new( type.any, 1 ) //-> 1
canReflect.new( type.any, {} ) //-> {}
```

## DefineClass

Schema:

```typescript
class Extended extends DefineClass {
  static seal = Boolean;
  
  static propertyDefaults = Primitive |
       PrimitiveFunction | 
       ConstructorFunction |
       TypeObject |
       PropDefinition;

  static define = PropDefinitions;

  get PROP_NAME(){}
  set PROP_NAME(){}

  METHOD_NAME(){}
}
```

### new ExtendedDefineClass({ [key:String]: Any })

Create an instance of a defined class.

Issues:

- [What should happen with properties that were not pre-defined](https://github.com/canjs/can-define-class/issues/44)? For example:
  ```js
  new ExtendedDefineClass({propNotDefined: "value"})
  ```
  `can-define` does not complain. 

  Solution: set seal to false if you want to enable this.


### new DefineClass(Object{ [key:String]: Any }) 

Creates an instance of a define class.

Example:

```js
const obj = new DefineClass({ foo: "bar" })

obj.foo //-> "bar"

obj.zed  = "abc" //-> works
```

Issues:


- [Should this be sealed or unsealed?](https://github.com/canjs/can-define-class/issues/43) - ANSWER: unsealed.
  - `DefineMap` is unsealed.
- If sealed, should we allow initial properties? Justin says yes. (doesn't matter anymore)



### seal

Controls if the object is sealed or not.

Issues:

- [Decide if sealed should be the default](https://github.com/canjs/can-define-class/issues/35)
- Should we seal in production? __No__ if performance is worse.

### defaults 

This would describe the default property definition object. This would be used for all properties for the 
object. The possible values would match the key values of a PropDefinitions object.

Issues:

- [Provide a way to describe default propdefinitions](https://github.com/canjs/can-define-class/issues/36)


### Other methods and properties

- `static can.defineInstanceProperty` - so `can-connect` can add _saving
- `listenTo` / `stopListening`
- `get(prop)` and `set(prop, value)`

Issues:

- `get()` and `set()` should not work with a sealed instance. But if we add a proxy, what's the point of these?
- How will StacheDefineElement be able to do `this.listenTo("click", function(){})`

### PropDefinitions

Schema:

```typescript
class Extended extends DefineClass {
  static define = PropDefinitions {
    [key: String]:
       Primitive |
       PrimitiveFunction | 
       ConstructorFunction |
       TypeObject |
       PropDefinition |
  }
}
```

Example:

```js
class Extended extends DefineClass {
  static define = {
    age: 36,                    // Primitive
    age: Number                 // PrimitiveFunction
    date: Date                  // Constructor function
    name: type.convert(String)  // TypeObject
    completed: {default: false} // PropDefinition,
    renderer: stache("{{foo}}") // Function
  }
}
```

Depending on the key's value in a prop definition, the following will happen:

- `Primitive` - Uses the primitive as the default 
  value.  This also sets the `type` to match the type of 
  the primitive value.
  
  Issues: 
  - [Allow primitives in place of a prop definition](https://github.com/canjs/can-define-class/issues/38)
- `PrimitiveFunction` - Sets the type to the `PrimitiveFunction`. This will be have "strict" typing.  Primitives like `Number` will use a `typeof` check to verify.
- `ConstructorFunction` - Sets the type to the `ConstructorFunction` value. This will be have "strict" typing. Non primitives will use an `instanceof` check.
- `TypeObject`- This will be the type, set as-is.
- `PropDefinition` - If an object is passed, it will be treated as a `PropDefinition` object.
- `Function` - If a function instance is passed, it will be treated as a default value and the `type` set to `Function`.



### PropDefinition

Schema:

```typescript
{
  type: 
        TypeObject | 
        PrimitiveFunction |
        ConstructorFunction | 
        FunctionFunction      //?

  default: 
        Primitive |
        Function |
        Object

  get default(){}
  
  get(){}
  set( [newVal] [,lastSet] ){}
  async( [resolve] ){}
  value( {resolve, listenTo, stopListening, lastSet}){},

  required: Boolean=false,
  enumerable: Boolean,
  serialize(value):Any
}
```

Example:

```js
{
  type: type.convert(String) // TypeObject
  type: Date                 // ConstructorFunction
  type: Number               // PrimitiveFunction
  type: Function             // FunctionFunction ??

  default: 1                 // Primitive
  default(){ return {}; }    // Function
  default: {}                // Object

  get default(){ return {}; }
  
  get(){
    return this.first + " " + this.last;
  }
  set(){
    this.sideEffect = 1;
  }
  set(value){ 
    return value;
  }
  set(value, currentValue){
    return currentValue;
  } 
  async(){
    return Todo.getList();
  }
  async(resolve){
    Todo.getList().then(resolve);
  }
  value( {resolve, listenTo, stopListening, lastSet}){
    resolve(5);
  }
  required: true,
  enumerable: false
  serialize: value => ""+value
}
```

Issues:

- What if the `PropDefinition` object is empty? This was a shorthand for the `any` type in `can-define`.__PUNT__

#### type 

#### default

Does the following based on the value:

- `Primitive` - Uses that primitive value as a default value.
- `Function` - Uses that primitive value as a default value.
  ```
  static define = { myRenderer: { default: stache(`look at me`) } };
  ```
  If you want a new function to be created everytime, use `get default(){}`
- `Object` - Warn user to use `get default(){}`.

Issues:

- [Allow providing a primitive as the default value](https://github.com/canjs/can-define-class/issues/37)
- Support a `resolve`
- As an alternative to warning when an `Object` is passed, we could either clone it or `Object.create()` it.

#### get default 

Issues:

- [Figure out a way to provide an object as the default value](https://github.com/canjs/can-define-class/issues/39)

#### get

#### set 

Issues:

- [Should we support other arguments?](https://github.com/canjs/can-define-class/issues/40)

#### async 

#### value

#### required

A value be passed on initialization. Undefined counts as being passed: `new Extended({prop: undefined})`. These checks are removed in production. Warn if `true` when there's a default property definition?

#### enumerable

If the property should be enumerable.  Non-enumerable properties are not serialized.


#### serialize

How to serialize the value.

## DefineArray 

```
class Extended extends DefineClass {
  static items = Primitive |
       PrimitiveFunction | 
       ConstructorFunction |
       TypeObject |
       PropDefinition;

  static seal = Boolean;
  
  static propertyDefaults = Primitive |
       PrimitiveFunction | 
       ConstructorFunction |
       TypeObject |
       PropDefinition;

  static define = PropDefinitions;

  get PROP_NAME(){}
  set PROP_NAME(){}

  METHOD_NAME(){}
}
```


## Other Types

### Reflect 

The following are some important methods:

- `canReflect.convert()`
- `canReflect.new()`
- `canReflect.isConstructorLike()`
- `canReflect.isMember()` ... does this exist?

### TypeObject

#### Properties:

- `can.new(value)` - Throw if not allowed, otherwise converts to the type.
- `can.isMember(value)` - Return true if a member of Type

### ConstructorFunction 

Any constructor function, including Builtins that pass `canReflect.isConstructorLike()`

Examples:

```
class Todo {
 method(){}
}
Date
```






### How to define "hungry" properties

https://github.com/canjs/can-define-class/issues/45

```
HungryDefineArrayOrObject {

}

HugryList  extends DefineArray {
    define {
        "#": {
            type: type.maybeConvert([Hungry|DefineList]) // does not work
        }
    }
}

Hungry extends DefineClass {
    define {
        "*": {
            type: type.maybeConvert([Hungry|DefineList]) // does not work
        }
    }
}

Todo extends DefineClass {
    static define = {
        meta: Hungry
    }
}


var todo = new Todo();

todo.meta = {
    foo: {bar: {}}
}

todo.meta.foo.bar.zed = "ted"
```

## Setting properties related to Type 

```js
class Type extends DefineClass {
  static define = { prop: Number }
}
const instance = new Type();
instance.prop = "1";  //-> throws `"1" is not a Number`
instance.prop = null //-> throws `null is not a Number`
```