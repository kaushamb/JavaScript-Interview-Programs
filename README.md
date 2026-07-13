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
