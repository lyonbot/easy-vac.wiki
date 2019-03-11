## What types are accepted?

In a VACData class, a field can be:

1. a string
2. a boolean
3. a number
4. a VACData
5. a classType that is registered by [`registerFieldType`](#registerFieldType)
   - It could be a Date, Buffer, ObjectId, Moment, WhatEverYouWant...
6. an array of *one type of the above*
   - :warning: **each element in the array must has the same type**

(See also: enum)

## How to declare a field's type?

Please declare type with `@Required` and `@Optional` decorator.

### JavaScript

Simply do it like this:

```
class MyForm extends VACData {
  @Required(String) id
  @Optional(Number) num = 1234  // default value
  @Optional(SubForm) another_form

  @IsArrayOf(String)
  @Required(Array) string_array
}
```

### TypeScript

1. Install "reflect-metadata": `npm install --save reflect-metadata`
2. Edit `tsconfig.json` and put this into `compilerOptions`**:

```js
  "emitDecoratorMetadata": true,
  "experimentalDecorators": true,
```

Then in your scripts, you may omit the argument of `@Required` or `@Optional`:

:warning: Always write the type for every field **even if a default value is provided**

```ts
class MyForm extends VACData {
  @Required id: string
  @Optional num: number = 1234  // Don't forget ": number" even if a default value is provided
  @Optional another_form: SubForm

  @IsArrayOf(String)
  @Required string_array: string[]

  // Override the type that declared in TypeScript
  @Required(Date) something: any
}
```

## registerFieldType

With this method, you may use a CustomClass as the type of fields' value.

The following types are already registered by default. You may use your own factory function by registering them again:

- Date (factory: `val => new Date(val)`)
- Buffer (factory: `val => new Buffer(val)`)

registerFieldType(classType[, factory])

- **classType** : the class you want to use
- **factory** *(optional)*: the factory function to make an instance. 
  - type: `(incomingValue: any) => InstanceType<classType>`
  - default: `val => new classType(val)` is used if not provided

Example in JavaScript:

```js
import {ObjectId} from "mongo"
import {registerFieldType, VACData, Required} from "easy-vac"

registerFieldType(ObjectId)   // new ObjectId(xxx)  is used while filling data
registerFieldType(Whatever, (val) => new Whatever(val, true))

class MyForm extends VACData {
  @Required(ObjectId) id
  @Required(Date) date
  @Optional(Buffer) buf
}

var data = new MyForm().fillDataWith({
  id: "507c7f79bcf86cd7994f6c0e",
  date: 1552273042926,
  buf: "Hello"
})

console.log(data)
// {
//   id: ObjectId("507c7f79bcf86cd7994f6c0e"),
//   date: Date("2019-03-11T02:57:22.926Z"),
//   buf: <Buffer 48 65 6c 6c 6f>
// }
```