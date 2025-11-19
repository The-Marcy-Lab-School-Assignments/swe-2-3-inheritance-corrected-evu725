# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1
**Inheritance** in object-oriented programming is the relationship where a **subclass** receives the **properties** and methods of a **superclass** and can add or modify features to give the subclass more behaviors. It allows developers to reuse common code instead of requiring it in every related class. This makes it easier to maintain shared properties in a common superclass over time. Inheritance also supports **polymorphism**, allowing different subclasses to be treated as the same type while having their own unique methods.

---

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2
When `rex.eat()` is invoked, the code first looks for the `eat` method on the `rex` object and we know that `rex` is an instance of the `Puppy` class. It then checks `Puppy.prototype`, but the `Puppy` class does not have the `eat` method. So it looks at `Dog.prototype`, but it still does not find it, so the lookup continues to `Animal.prototype` where it finds `eat()`. This process is called a **prototype chain** and it should look like this: 
```js
rex -> Puppy.prototype -> Dog.prototype -> Animal.prototype -> Object.prototype -> null 
```
Since `Puppy` inherits from `Dog` and `Dog` inherits from `Animal`, `rex` can use methods defined in its superclasses. The console will return `"eating"` from the `Animal` class. 


--- 

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    // YOUR CODE HERE
    super(name, salary);
    this.department = department;
  }
  getDetails() {
    // YOUR CODE HERE - should include both the Employee details 
    // AND the department info
    return super.getDetails() + ` (${this.department} Department)`;
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3
The `super` keyword lets a subclass access methods or properties from it parent class to extend or override them.