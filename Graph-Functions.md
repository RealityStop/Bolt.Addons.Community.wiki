We have the ability to directly reference machines like classes, but graphs don't have functions built into their declaration. We can get around this by combining a Sub Graph/Super Unit, a [Delegate](https://github.com/RealityStop/Bolt.Addons.Community/wiki/Delegates), and the ability to reference machines as instances.

Simply create a graph variable. Any name is fine. It's beneficial to give some sort of indicator it's for a function, not a variable, we'll use an asterisk. The variables will always be null prior to entering Play Mode, but make sure to set the type of the variable to the type of the delegate.

Place an On Enable into Once and set the function variable to the Delegate Value Output port. This will allow for an easy setup phase, that only occurs one time. 

![FunctionExample](https://i.imgur.com/iAWjZ51.png)

<img width="331" height="173" alt="image" src="https://github.com/user-attachments/assets/02d6fb46-d799-43f4-b96c-ebd726161704" />

The first time a value is retrieved from this port, it is initialized, setting up the wrapper instance. Therefore we must do this in the graph. That's it.

You will end up with variables that act like class functions.

<img width="549" height="301" alt="image" src="https://github.com/user-attachments/assets/9b878c98-2596-460b-8141-86891e44d98c" />