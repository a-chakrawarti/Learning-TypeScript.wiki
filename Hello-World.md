## Hello, World!

```typescript
let msg = "Hello, world!";
console.log(msg);
```

- Save the file as .ts extension before compiling.

- To compile the file, open up the terminal and run

- `tsc <filename>`: You could leave the extension '.ts' out while compiling.

- After successful compilation/transpilation of the TS file, a JS file will be generated with the same name on the same directory.

- Run the JS code in node using `node <filename>`

- You will be presented with an error `Cannot redeclare block-scoped variable 'msg'` on the TS file because the TS file is treated as a script rather than a module. Module has it's own scope whereas scripts share the global scope.

- To get around this add `export {}`, this exports nothing and in-turn makes it behave like a module.

- To get around recompiling on every edit do the below so it compiles on-save
  `tsc <filename> --watch`
