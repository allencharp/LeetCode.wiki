Suppose we have to complete certain tasks that depend on each other. Their relationship is modeled in the directed graph below

![](https://algocoding.files.wordpress.com/2015/04/topological_sorting.png)

We want to determine an order for the tasks. Obviously, the order cannot be arbitrary since for example we cannot have lunch without having cooked the food before and having washed the dishes. Here are two algorithms that help us find such an order also known as topological sort.

Let’s implement the directed graph before we delve into the algorithms. We will use a Python dictionary whose keys are the nodes and the values are the adjacency lists.

``` python
graph_tasks = { "task A" : ["task C", "task D"],
                "task B" : ["task C"],
                "task C" : [],
                "task D" : ["task E"],
                "task E" : ["task F"],
                "task F" : [] }
```
the dictionary means we need to finish task A, then we could start to do task C and task D.

Here we need to use topology to handle the problem !

### Kahn’s algorithm
Kahn's way is simple, get the items without incoming ones (such as task C and task F), put them at the rear of the list and them remove from parent items (such as task A and task E). Then recursively repeat the above operation.


### Modified DFS algorithm
Use Depth-first Search algorithm to get the topological order. 
Firstly, get the task A and Task B, then recursively DFS search the task A


The running time of above algothrim takes O(N+E), google [handshaking lemma](https://en.wikipedia.org/wiki/Handshaking_lemma) for more information