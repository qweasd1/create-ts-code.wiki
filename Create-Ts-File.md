# Create Ts File
to use create-ts-file, you need to first import it as following
```typescript
import {file} from "create-ts-code";
```

The ```file``` function accept an ***function*** as paramter which describe the structure of the emit ts file. E.g. If we want to generate a .ts file like the following:
```typescript
console.log("hello world!")
```
We can use the following code:
```
import {file} from "create-ts-code";

console.log(file(({
  $line
})=>{
  $line('console.log("hello world!")')
}))
```
We call the function passed into ```file()``` ***builder function***. The ***builder function*** has two arguments. The first argument is used to get ***building elements*** like "$line", "$let", "$class", "$interface"..., you can see the complete API reference [here](), The second argument is exactly the same as the first one but was used for encapsulation. We will discuss encapsulation [here]()