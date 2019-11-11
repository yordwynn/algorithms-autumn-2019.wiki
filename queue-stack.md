# Стеки и очереди

## Первая часть (4 балла)

> Стеки и очереди нужно реализовывать таким образом, чтобы не было ограничения на количество элементов.

Реализуйте по вариантам структуру хранения данных. Номер варианта - номер в списке по модулю 4.

1. Очередь на связном списке
2. Реализация стека на связном списке
3. Реализация очереди на массиве ([циклическая очередь](https://neerc.ifmo.ru/wiki/index.php?title=%D0%9E%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C))
4. Реализация стека на массиве

## Вторая часть (4 балла)

Решите задачу, используя стек или очередь (можно использовать стандартные стеки и очереди в вашем языке программирования, использовать свою реализацию не обязательно). Номер варианта - номер в списке по модулю 10.

1. Three in One
2. Stack Min
3. Stack of Plates
4. Queue via Stacks
5. Sort Stack
6. Stack Avg
7. Animal Shelter
8. Stack via Queue
9. Design Circular Deque
10. Task Scheduler

## Условия задач

### 1. Three in One

Describe how you could use a single array to implement three stacks.

### 2. Stack Min

How would you design a stack which, in addition to push and pop, has a function min which returns the minimum element? `Push`, `pop` and `min` should all operate in `0(1)` time.

### 3. Stack of Plates

Imagine a (literal) stack of plates. If the stack gets too high, it might topple. Therefore, in real life, we would likely start a new stack when the previous stack exceeds some threshold. Implement a data structure `SetOfStacks` that mimics this. `SetOfStacks` should be composed of several stacks and should create a new stack once the previous one exceeds capacity. `SetOfStacks.push()` and `SetOfStacks.pop()` should behave identically to a single stack (that is, `pop()` should return the same values as it would if there were just a single stack).

### 4. Queue via Stacks

Implement a `MyQueue` class which implements a queue using two stacks.

### 5. Sort Stack

Write a program to sort a stack such that the smallest items are on the top. You can use an additional temporary stack, but you may not copy the elements into any other data structure (such as an array). The stack supports the following operations: `push`, `pop`, `peek`, and `isEmpty`.

### 6. Stack Avg

How would you design a stack which, in addition to `push` and `pop`, has a function `avg` which returns the average value for the items in the stack? `Push`, `pop` and `avg` should all operate in `0(1)` time.

### 7. Animal Shelter

An animal shelter, which holds only dogs and cats, operates on a strictly "first in, first out" basis. People must adopt either the "oldest" (based on arrival time) of all animals at the shelter, or they can select whether they would prefer a dog or a cat (and will receive the oldest animal of that type). They cannot select which specific animal they would like. Create the data structures to maintain this system and implement operations such as enqueue, `dequeueAny`, `dequeueDog`, and `dequeueCat`. You may use the built-in `List` data structure.

### 8. Stack via Queue

Implement a `MyStack` class which implements a stack using two queues.

### 9. [Design Circular Deque](https://leetcode.com/problems/design-circular-deque/)

### 10. [Task Scheduler](https://leetcode.com/problems/task-scheduler/)
