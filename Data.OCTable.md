Open-closed table for task scheduling. This algorithm helps with this scenario:
> First you get a task from the "open" table. When handling it you may create some more tasks. Some of the new tasks may be the same as what you already processed, which should be ignored. So you need a "closed" table, where you store all the tasks you've handled.

The OCTable is a Monad, where you can push tasks to the open table, and pop from it. The processed tasks are automatically moved to the closed table. Repeated tasks are ignored, as long as the task type is instance of `Eq`.

------------
## Data.OCTable types
```Haskell
newtype OCTableT a m b
instance Monad m => Monad (OCTableT a m)
instance MonadTrans (OCTableT a)
```
`OCTableT a` is a Monad Transformer, where `a` is the type of the task, `m` is a Monad, `b` is the type of the result.

---------
## Data.OCTable functions
```Haskell
pushTaskT::(Eq a, Monad m)=>a->OCTableT a m ()
```
Push the task to the open table. In this function it checks if the pushed task is duplicated.

```Haskell
popTaskT::(Eq a, Monad m)=>OCTableT a m a
```
Pop a task from the open window. Returns `undefined` if the open table is empty.

```Haskell
untilExhaustedT::[a]->OCTableT a IO ()->IO ()
```
Feed a list of original tasks to an OCTable and keep it running until the open table is empty. Since this process doesn't explicitly return results, the `b` type should be `()` and the Monad `m` should be `IO` to make sure the work is useful.

-----------
### See also:
- [Get Started](Get-Started)
