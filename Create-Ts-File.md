# Create Ts File
to use create-ts-file, you need to first import it as following
```typescript
import {file} from "create-ts-code";
```

The ```file``` function accept an ***function*** as paramter which describe the structure of ts file. E.g. If we want to generate a .ts file like the following:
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
