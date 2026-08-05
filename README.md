# JavaScript-Interview-Programs

function outerFuntion(){
   let counter=0;
   function innerfunction(){
      count++
   }
   return innerfunction;
}

let callthis= outerFunction();

console.log(callthis());//1
console.log(callthis());//2
console.log(callthis());//3


///////////////////////////////////

function debounce(fn, delayMs) {
  let timerId;

  return function (...args) {
    // Clear any pending timer if the user triggers the event again
    clearTimeout(timerId);
    
    // Set a new timer
    timerId = setTimeout(() => {
      fn.apply(this, args);
    }, delayMs);
  };
}

// Usage Example:
const handleSearchInput = debounce((searchTerm) => {
  console.log(`Executing API search for: "${searchTerm}"`);
}, 500);

// Simulating fast typing:
handleSearchInput("J");
handleSearchInput("Java"); 

//////////////////////////////////

const transactions = [
  { type: "income", amount: 2500, category: "Salary" },
  { type: "expense", amount: 120, category: "Groceries" },
  { type: "expense", amount: 45, category: "Transport" },
  { type: "income", amount: 300, category: "Freelance" }
];

// Calculate net balance
const totalBalance = transactions.reduce((sum, tx) => {
  return tx.type === "income" ? sum + tx.amount : sum - tx.amount;
}, 0);

// Filter out high expenses
const highExpenses = transactions
  .filter(tx => tx.type === "expense" && tx.amount > 50)
  .map(tx => `${tx.category}: $${tx.amount}`);

console.log(`Total Balance: $${totalBalance}`);
console.log("High Expenses:", highExpenses);



///////
if (!Array.prototype.myFilter) {
  Array.prototype.myFilter = function (callback, thisArg) {
    // 1. Ensure the method is called on a valid object (not null/undefined)
    if (this == null) {
      throw new TypeError("Array.prototype.myFilter called on null or undefined");
    }

    // 2. Ensure the callback is a function
    if (typeof callback !== "function") {
      throw new TypeError(callback + " is not a function");
    }

    // 3. Convert 'this' to an Object and handle sparse arrays
    const O = Object(this);
    const len = O.length >>> 0; // Ensures length is a positive integer
    const result = [];

    // 4. Loop through array indices
    for (let i = 0; i < len; i++) {
      // Check if the property exists (handles sparse arrays with empty slots)
      if (i in O) {
        const element = O[i];

        // 5. Call the callback passing (element, index, originalArray)
        // Set 'this' context using callback.call() if thisArg is provided
        if (callback.call(thisArg, element, i, O)) {
          result.push(element);
        }
      }
    }

    return result;
  };
}

////////

const numbers = [10, 20, 30, 40];

// With initialValue = 0
const sum = numbers.myReduce((acc, curr) => acc + curr, 0);
console.log(sum); // Output: 100

// Without initialValue (uses numbers[0] as initial accumulator)
const sumNoInitial = numbers.myReduce((acc, curr) => acc + curr);
console.log(sumNoInitial); // Output: 100

const people = [
  { name: 'Alice', role: 'Admin' },
  { name: 'Bob', role: 'User' },
  { name: 'Charlie', role: 'Admin' }
];

const groupedByRole = people.myReduce((acc, person) => {
  const role = person.role;
  if (!acc[role]) {
    acc[role] = [];
  }
  acc[role].push(person);
  return acc;
}, {});

console.log(groupedByRole);
/*
Output:
{
  Admin: [ { name: 'Alice', role: 'Admin' }, { name: 'Charlie', role: 'Admin' } ],
  User: [ { name: 'Bob', role: 'User' } ]
}
*/
/////

class MyPromise {
  // Promise states
  static PENDING = 'pending';
  static FULFILLED = 'fulfilled';
  static REJECTED = 'rejected';

  constructor(executor) {
    this.state = MyPromise.PENDING;
    this.value = undefined;
    this.reason = undefined;
    
    // Store callbacks for async resolution
    this.onFulfilledCallbacks = [];
    this.onRejectedCallbacks = [];

    const resolve = (value) => {
      // Handle resolving with another MyPromise instance
      if (value instanceof MyPromise) {
        return value.then(resolve, reject);
      }

      if (this.state === MyPromise.PENDING) {
        // Queue state change to ensure microtask-like async execution
        queueMicrotask(() => {
          if (this.state !== MyPromise.PENDING) return;
          this.state = MyPromise.FULFILLED;
          this.value = value;
          this.onFulfilledCallbacks.forEach((cb) => cb(this.value));
        });
      }
    };

    const reject = (reason) => {
      if (this.state === MyPromise.PENDING) {
        queueMicrotask(() => {
          if (this.state !== MyPromise.PENDING) return;
          this.state = MyPromise.REJECTED;
          this.reason = reason;
          this.onRejectedCallbacks.forEach((cb) => cb(this.reason));
        });
      }
    };

    try {
      executor(resolve, reject);
    } catch (error) {
      reject(error);
    }
  }

  then(onFulfilled, onRejected) {
    // Default handlers to pass values down the chain if not provided
    onFulfilled = typeof onFulfilled === 'function' ? onFulfilled : (v) => v;
    onRejected =
      typeof onRejected === 'function'
        ? onRejected
        : (err) => {
            throw err;
          };

    // .then() returns a new promise for method chaining
    return new MyPromise((resolve, reject) => {
      const handleFulfilled = () => {
        try {
          const result = onFulfilled(this.value);
          resolve(result);
        } catch (error) {
          reject(error);
        }
      };

      const handleRejected = () => {
        try {
          const result = onRejected(this.reason);
          resolve(result);
        } catch (error) {
          reject(error);
        }
      };

      if (this.state === MyPromise.FULFILLED) {
        queueMicrotask(handleFulfilled);
      } else if (this.state === MyPromise.REJECTED) {
        queueMicrotask(handleRejected);
      } else if (this.state === MyPromise.PENDING) {
        this.onFulfilledCallbacks.push(handleFulfilled);
        this.onRejectedCallbacks.push(handleRejected);
      }
    });
  }

  catch(onRejected) {
    return this.then(null, onRejected);
  }

  // --- Static Helper Methods ---

  static resolve(value) {
    if (value instanceof MyPromise) return value;
    return new MyPromise((resolve) => resolve(value));
  }

  static reject(reason) {
    return new MyPromise((_, reject) => reject(reason));
  }

  static all(promises) {
    return new MyPromise((resolve, reject) => {
      const results = [];
      let completedCount = 0;

      if (promises.length === 0) {
        return resolve([]);
      }

      promises.forEach((p, index) => {
        MyPromise.resolve(p)
          .then((value) => {
            results[index] = value;
            completedCount++;
            if (completedCount === promises.length) {
              resolve(results);
            }
          })
          .catch(reject);
      });
    });
  }
}



//