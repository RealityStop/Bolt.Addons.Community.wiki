# Plus Equals

**Category:** Variables

**Description:**  
The *Plus Equals* unit performs an addition assignment on a numeric variable. It takes a variable and an increment value, adds the increment to the variable’s current value. It's the short way of doing `variable = variable + increment`.

**Ports:** 

- **Control Input:** *Assign* – triggers the operation when this port receives flow.  
- **Control Output:** *Assigned* – continues the flow after addition.  
- **Value Input:** *Name* – the original numeric value (e.g., int, float) that will be incremented.  
- **Value Input:** *Amount* – the numeric value to add to the variable.  
- **Value Output:** *Post Increment* – the new numeric value of the variable after addition.