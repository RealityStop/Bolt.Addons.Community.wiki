You may have C# scripts in your project, that have IEnumerator methods. These methods can be called as Coroutines or yielded within another method that is being run as a Coroutine. It is now possible to get and use this behavior in a graph Coroutine marked event. Just plug in a method that returns IEnumerator and the flow will continue after it's complete.

_THIS ENTRY IS UNDER CONSTRUCTION_