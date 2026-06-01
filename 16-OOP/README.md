# 16 — Object-Oriented Programming (OOP)

OOP organizes code around objects — combining data and behavior together.

## The Four Pillars
1. **Encapsulation** — bundle data + methods, hide internals
2. **Abstraction** — expose only what's necessary
3. **Inheritance** — child classes extend parent classes
4. **Polymorphism** — same method name, different behavior per class

## Classes

```javascript
class Animal {
  #energy = 100; // private field

  constructor(name, sound) {
    this.name = name;
    this.sound = sound;
  }

  speak() { return `${this.name} says ${this.sound}!`; }
  get energyLevel() { return this.#energy; }
  static create(name, sound) { return new Animal(name, sound); }
}

const dog = new Animal("Rex", "Woof");
console.log(dog.speak()); // "Rex says Woof!"
```

## Inheritance

```javascript
class Dog extends Animal {
  constructor(name, breed) {
    super(name, "Woof"); // call parent constructor
    this.breed = breed;
  }

  speak() {
    return `${super.speak()} (${this.breed})`; // call parent method
  }
}

const buddy = new Dog("Buddy", "Labrador");
console.log(buddy.speak()); // "Buddy says Woof! (Labrador)"
console.log(buddy instanceof Animal); // true
```

## Encapsulation (Private Fields)

```javascript
class BankAccount {
  #balance;

  constructor(owner, balance = 0) {
    this.owner = owner;
    this.#balance = balance;
  }

  deposit(amount) { this.#balance += amount; return this; }
  withdraw(amount) {
    if (amount > this.#balance) throw new Error("Insufficient funds");
    this.#balance -= amount;
    return this;
  }
  get balance() { return this.#balance; }
}

const acct = new BankAccount("Alice", 1000);
acct.deposit(500).withdraw(200);
console.log(acct.balance); // 1300
// acct.#balance ← SyntaxError, truly private
```

## Practice Exercises
1. Create a `Vehicle` class. Extend with `ElectricVehicle` that adds `batteryRange`.
2. Build a `Stack` class with `push`, `pop`, `peek`, `isEmpty` using a private array.
3. Create shapes hierarchy: `Shape` → `Circle`, `Rectangle`, `Triangle` each with `area()`.
