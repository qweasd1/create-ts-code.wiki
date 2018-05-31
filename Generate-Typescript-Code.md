# Generate Typescript Code

In this section, we will go thorough the basic usage of **building elements**. 

## Building Elements
Building elements are fluent interface to help create ts code quickly and easily. Usually, they map to the keywords of typescript. 

Let's see some samples (we ignore the 'import' clause for all the samples ):

// create 1 line of code
```typescript
file(({
  $line
})=>{
  $line("console.log('something')")
})
```

```typescript
// output 
console.log('something')
```


 