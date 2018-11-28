 This page contains the list of all conventions that should be used while creating code for the **VetMedSim** project. Please note that any violation of those principles will most likely result in rejection of the pull request. We understand that this approach might seem harsh, but we find it worth the effort.

# Rules

 In case you want to refer to any of those rules (mostly in pull requests), please use the format:

  *Rule: <name_of_rule_section> <name_of_rule>*

 ## Comments

 We would like our code to be thoroughly and clearly commented. However, comments can easily overrun the code base. Therefore we have established standards, which should help maintain the code documented while minimizing the space comments actually take.

 ### Classes, Interfaces, Enums

 All those structures should be commented according to *C#* documentation standards with their *summary* starting with a verb.

```c#
/// <summary>
/// Represents one item in player's inventory
/// </summary>
public class Item
{
 ...
}
```

 ### Functions
 
 Functions uphold all the rules specified in the previous section, but following additional rules apply:
 - *param* lines should be sorted in the order they are required by the function
 - *returns* should start with a noun (definitely should **NOT** contain a word *Returns*)

 Also, all functions that *implement* or *override* behavior should **NOT** have documentation provided, because the documentation should be located near the function declaration and providing it again would break the *DRY* principle (and potentially introduce actualization anomalies).

 ### Properties and Fields
 
 All the properties and fields should be commented using the *summary* comment.

 ### In-block comments

 The use of in-block comments is strictly prohibited. If you feel like the code in block needs explanation, first think if it really cannot be simplified. If this is the simplest way to write that piece of code, create a new function and move that code in there instead of using in the block comment.

 The only exception for this rule is the use of a comment inside an empty block of code, which states, that the mentioned block has been left blank on purpose.

```c#

public Item()
{
  // intentionally left blank
}
```

 ## Typing conventions

 This section might seem trivial to you, but it is vital to have all the developers on the same page, otherwise the codebase starts to get rusty pretty fast and commit difs will grow dramatically.

 ### Blocks

 The opening and closing curly brackets should always be on their own separate line (even in case of one line blocks and loops).

```c#
if( condition )
{
  ...
}
else
{
  ...
}
```

 ### Parentheses

 To improve readability of the code, all content inside parentheses (function parameters and arguments, loops, if statements, ...) should be separated from its encolsing parenthesis by one space.

 On the other hand, the function call (or control declaration) should **NOT** be separated from the following parenthesis by a space.

```c#
public int Clamp( int value, int lowerBound, int upperBound )
{
  ...
}
  ...
if( condition )
{
  ...
  FunctionCall( argument, otherArgument );
  ...
}
 ...
foreach( var item in items )
{
  ...
}
```
 
 ### Indentation

 Each level of nesting should have its own level of indentation, which is one higher than the previous one. The first level of indentation starts at the very left side of the screen and every two levels differ by exactly one tab.

 ### Return statements

 The line right before return statement should be empty unless the block the return statement is contained in does not contain anything else.

```c#
  ...
  SomeFunctionCall();

  return true;
}
 ...
{
  return false;
}
```

 ## Naming conventions

 To add a little bit more intuition and allow faster orientation, we have agreed on a few naming conventions:
 - **baseline**: camel case notation
 - **properties**: start with an uppercase letter
 - **fields**: start with an underscore ("_") followed by a lowercase letter
 - **interfaces**: start with a capital "I" followed by its name starting with a capital letter

 ## File ordering

 To be able to quickly navigate even really chunky files, it is reasonable to enforce the same structure across all files.

 ### Usings

 The *using* statements should be located on the very first lines of the file. Also, they should be sorted alphabetically and there should be no unused statements.

 ### Regions

 Regions are a great way of separating the file into sections. Therefore we have agreed to use regions and sort them in the following order:
 1. Constants
 2. Fields
 3. Properties
 4. Constructors
 5. Overrides
 6. Functions
 7. \<Interfaces\> (called by their name in the order they are specified in the class definition)

 If some of those regions should be empty, they should be omitted. 

 ## Additional rules

 There are a few more additional rules that do not fit into any of previous categories, so they were put in here.

 ### Namespaces

 Even though **Unity** does not create namespaces by default, we decided to use them (so please do).

 ### Early returns

 To save some indentation during a lot of nesting, please use early return strategy demonstrated in the following example:

 **DO:**

```c#
if( !condition )
{
  return;
} 

RestOfFunction();
```

 **DON'T:**

```c#
if( condition )
{
   RestOfFunction();
}
```