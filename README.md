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