# Loading
First, load `background-tasks` with Node's `require` function.
```js
const BackgroundQueue = require("background-tasks");
```

# Constructing
Now you need to construct the `background-tasks` class. With it, you have two optional parameters, in an object.
| Name      | Default               | Data type      | Description                               |
|-----------|-----------------------|----------------|-------------------------------------------|
| Threads   | Total CPU threads - 1 | Number (min 1) | The number of workers                     |
| Variables | {}                    | Object         | Global variables, defined in every worker |
> _Note: For variables, see [variables](./variables)_
```js
new BackgroundQueue({
  threads: 1, // One thread/worker
  variables: {
    var1: 1,
    var2: 2,
    var3: 3
  }
});
```

# Tasks
To queue or execute tasks, see [tasks](./tasks).

# Events
For events, look at [events](./events)