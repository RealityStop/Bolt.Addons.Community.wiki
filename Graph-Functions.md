We have the ability to directly reference machines like classes, but graphs don't have functions built into their declaration. We can get around this by combining a Sub Graph/Super Unit, a Delegate, and the ability to reference machines as instances.

Simply create a graph variable. Any name is fine. It's beneficial to give some sort of indicator it's for a function, not a variable, we'll use an asterisk. The variables will always be null prior to entering Play Mode, but make sure to set the type of the variable to the type of the delegate.

Place an On Enable into Once and set the function variable to the Delegate Value Output port. This will allow for an easy setup phase, that only occurs one time. 

<img width="639" height="437" alt="image" src="https://github.com/user-attachments/assets/dbfb5055-704f-461c-ba55-336836d5876d" />

<img width="331" height="157" alt="image" src="https://github.com/user-attachments/assets/563b39d8-5d27-41d1-8565-ae5033c28d03" />

The first time a value is retrieved from this port, it is initialized, setting up the wrapper instance. Therefore we must do this in the graph. That's it.

You will end up with variables that act like class functions.

<img width="606" height="428" alt="image" src="https://github.com/user-attachments/assets/60d3f1b3-144a-419a-ada1-1cc4345c415d" />