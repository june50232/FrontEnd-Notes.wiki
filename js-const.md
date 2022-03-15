```
const test = { a: 1 };
var output = (function() {
  test.a = "2";
  delete test.a; 
  // const test 還在，不可刪
  // 但 test.a 可以刪
  return test.a;
})();
console.log(output);
// undefined

```