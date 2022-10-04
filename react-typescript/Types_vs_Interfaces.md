# Types vs Interfaces

**Interfaces**: describe data shapes.

**Types**: define a data type.

## Declaration Merging

This can be done with interfaces, but not with types. Below example shows two interfaces with the same name are implicitly merged into one.

```
interface Song {

  artistName: string;

};

interface Song {

  songName: string;

};

const song: Song = {

  artistName: "Freddie",

  songName: "The Chain"

};
```

---

## Extends and Implements

Interfaces can be extended:

```
class Car {

  printCar = () => {

    console.log("this is my car")

  }

};

interface NewCar extends Car {

  name: string;

};

class NewestCar implements NewCar {

  name: "Car";

  constructor(engine:string) {

    this.name = name

  }

  printCar = () => {

    console.log("this is my car")

  }

};
```

---

## Intersection

Allows the combination of different types into a new single type:

```
type Name = {

  name: “string”

};

type Age = {

  age: number

};

type Person = Name & Age;
```

We can create a new intersection type combining two interfaces, but not the other way round, so we cannot create an interface combining of two types:

```
interface Name {

  name: “string”

};

interface Age {

  age: number

};

type Person = Name & Age;
```

---

## Unions

We can create new types that can have the value of one a more types:

```
type Cat = { 
  name: “string”

};

type Dog = { 
  name: “string”

};

type Pet = Cat | Dog;
```

Just like intersections, we can create new union types combining interfaces but not vice versa:

```
interface Cat = {  
  name: “string”

};

interface Dog = {  
  name: “string”

};

type Pet = Cat | Dog;
```

---

## When to use types or interfaces?

Types: return types of functions

Interfaces: ideal for props in react components.
