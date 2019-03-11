## What types are accepted?

In a VACData class, a field can be:

1. a string
2. a boolean
3. a number
4. a VACData
5. a classType that is registered by [`registerFieldType`](#registerFieldType)
   - It could be a Date, ObjectId, Moment or WhatEverYouWant
6. an array of *one type of the above*
   - Note that **each element in the array must has the same type**

(See also: enum)

## registerFieldType

With this method, you may use a CustomClass as the type of fields' value.

The following types are already registered by default:

- Date

registerFieldType(classType[, factory])

- **classType** : the class you want to use
- **factory** *(optional)*: the factory function to make an instance. 
  - type: `(incomingValue: any) => InstanceType<classType>`
  - default: `val => new classType(val)` is used if not provided

Example in JavaScript:

```js
import {ObjectId} from "mongo"
import {registerFieldType, VACData, Required} from "easy-vac"

// registerFieldType(Date)    // Date is registered by default
registerFieldType(ObjectId)   // new ObjectId(xxx)  is used while filling data
registerFieldType(Whatever, (val) => new Whatever(val, true))

class MyForm extends VACData {
  @Required(ObjectId) id
  @Required(Date) date
}

var data = new MyForm().fillDataWith({
  id: "507c7f79bcf86cd7994f6c0e",
  date: 1552273042926,
})

console.log(data)
// {
//   id: ObjectId("507c7f79bcf86cd7994f6c0e"),
//   date: Date("2019-03-11T02:57:22.926Z")
// }
```