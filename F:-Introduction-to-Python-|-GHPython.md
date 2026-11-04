> Here you can find a summary on the use of Python in Grasshopper.
>
> Additional information on the interface, application of Python in Grasshopper and general Python applications can be found in these links:
> * [Python-Grasshopper Interface (from: Rhino3d)](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/), 
> * [Python use of numbers, text and lists (from: Python Docs)](https://docs.python.org/3/tutorial/introduction.html#),
> * [RhinoCommon API (from: Rhino Developer)](https://developer.rhino3d.com/api/rhinocommon/)
> * [General Python tutorial (by: W3 schools)](https://www.w3schools.com/python)
> * [RhinoCommon API reference (from: Rhino3d Developer)](https://developer.rhino3d.com/api/rhinocommon/assembly/rhinocommon/)
> 
> Which have also been used as references for the content.

<details>
<summary>

## <img src="https://static.food4rhino.com/cdn/farfuture/rv63dT27jZmerqn1AcJHwcHjxEKK5WHvaEOnzhbcLQc/mtime:1680615381/sites/default/files/public/users-files/mcneeleurope/app/pythonlogo.png" width="30"> Interface

</summary>

The **Python** component can be found under the _Maths_ menu.

The **Script Editor** window opens up when `double-clicking` the component. To run scripts, you can press the `play button` or `F5`.


<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Menu.png"> 

</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/python_input_button.png" width="100"> Inputs & Outputs

</summary>

The `Inputs` can be **added** by zooming in on the component and clicking the addition signs, and **renamed** by double-clicking and entering the name in the available text field.

***

### Input modification

Different **Type Hints** and **Access** options are available. This will modify how the component processes the input.

**Type Hints** are used to select types of elements. This includes _booleans_, _Point3D_, _Plane_, _string_, and other element types available in Grasshopper.

The **Access** types available are:
| Access  | Description |
| ------------- | ------------- |
| Item | Every data item will be treated individually. |
| List | The data will be treated as a list structure. (Every branch will transform into a sublist.) |
| Tree | The data will be treated as a GH tree. The data structure will be kept. |

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Inputs.png"> 

***

### out

The `out` output functions as a **Standard Output/Error** parameter option. It displays the information that is **printed** with `print()`, the **errors**, and other information generated while running the code. It can also be **disabled** by double-clicking on the output and deselecting the _out_ option.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Out.png"> 

> `print()` is a common function in Python. It is used to print a specified message on the screen. It is useful to visualize any type of information used in the code.

</details>

<details>
<summary>

## Basic applications

</summary>

### Commenting

**Commenting** code allows adding additional information. This can be done by using `#` or `"""`:
````
# This is a comment

"""
This is also a comment
"""
````
***

### Value application

The variables can be any word (not only letters).

When used in Grasshopper, values can be used **directly** in the line (1), assigned to **variables** (2), or assigned to the **inputs** of the component (3). 

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Math2.png">

Using variables is useful because they can be called at any point, specified with a purpose outside the component, linked to geometry in the code, and used for other functions.

***

### Mathematical operations

Any type of arithmetic operation can be carried out in Python. The operations can also be combined and/or called from variables:
````
subtotal = 5 * 10
applied_discount = (1 - 0.1)
total = subtotal * applied_discount

print(total)
>> returns:
>> 0.9
````
````
amount = 5
unit_price = 10
discount = 0.1

subtotal = amount * unit_price
total = subtotal * (1 - discount)
print(total)

>> returns:
>> 0.9
````
****

#### Arithmetic operators

Here are some common arithmetic operators:

| Operator  | Name |
| ------------- | ------------- |
| + | addition |
| - | subtraction |
| * | multiplication |
| / | division |
| % | modulus |
| ** | exponential |
| // | floor division |

****

#### Number types

As in Grasshopper, the values can be specified as **integers** (`int`) or **floats** (`float`). Some functions require one or the other type; integers are also useful for removing decimal numbers. This can be specified with parentheses:

````
number = 0.5
value = int(number)
print(value)

>> returns:
>> 0
````

````
number = 10
value = float(number)
print(value)

>> returns:
>> 10.0
````

> `round()` can also be used to remove the decimal numbers

***
### Text applications

Python can manipulate text (represented by the string type `str`). Strings can also be specified by adding `"` or `'`.
```` 
"This is a string"
str(This is also a string)
```` 

Multiple strings can be **merged** by using `+`:

```` 
s1 = "Str"
s2 = "ing"
complete_word = s1 + s2
print(complete_word)

>> returns:
>> String
````
Specific letters can also be **selected** by using `[]`:
````
# single letters
word = "String"
new_word = word[1] + word[3] + word[5]
print(new_word)

>> returns:
>> tig
````
````
# sets of letters
word = "String"
new_word = word[1:4]
print(new_word)

>> returns:
>> tri
````
````
# letters after
word = "String"
new_word = word[2:]
print(new_word)

>> returns:
>> ring
````
````
# letters before
word = "String"
new_word = word[:2]
print(new_word)

>> returns:
>> St
````

It is also possible to **assign** multiple variables in a line:

````
x, y, z = "Orange", "Banana", "Cherry"
print(y)
>> returns:
>> Orange
````
````
fruits = ["apple", "banana", "cherry"]
x, y, z = fruits
print(y)
>> returns:
>> banana
````

***

### Booleans & Operators

**Booleans** are `true` or `false` values. They are useful, for example, when using **operators**.

**Booleans** can also be represented with `0` and `1`:

| Boolean | Value |
| ------------- | ------------- |
| 0 | False |
| 1 | True |

#### Comparison operators

Comparison operators allow comparing two values and include:

| Operator  | Name |
| ------------- | ------------- |
| == | equal|
| != | different |
| > | greater than|
| < | smaller than |
| >= | greater than or equal to |
| <= | less than or equal to |

Examples:
````
print(10 > 9)
>> returns:
>> True
````
````
print(10 == 9)
>> returns:
>> False
````
````
print(10 < 9)
>> returns:
>> False
````

#### Ternary operators

These operators can be used to launch actions using **ternary operators** with `if`, `elif`, or `else`. These are some examples:

````
a = 10
b = 9

if a > b:
   print("larger")
elif a == b:
   print("equal")
else:
   print("smaller")

>> returns:
>> larger
````

#### Logical operators

Logical operators can be used to combine conditional statements or variables:

| Operator  | Name |
| ------------- | ------------- |
| and | _True_ if both statements are equal |
| or | _True_ if either statement is equal |
| not | _True_ if the statement is not equal |

Examples:

````
x = 5

print(x > 0 and x < 10)
>> returns:
>> True

print(x > 0 not False)
>> returns:
>> True
````

#### Identity operators

Identity operators are used to compare objects and check equality:

| Operator  | Name |
| ------------- | ------------- |
| is | _True_ if both variables are the same |
| is not | _True_ of both values are not the same |

````
x = ["one", "two"]
y = ["one", "two"]
z = "one"

print(x is y)
>> returns:
>> True

print(x is z)
>> returns:
>> False
````

#### Membership operators

These operators can be used to check inclusion in a list:

| Operator  | Name |
| ------------- | ------------- |
| in | _True_ if the value is in the list |
| not in | _True_ if the value is not in the list |

Examples:
````
x = ["one", "two", "three"]

print("one" in x)
>> returns:
>> True
````
***
</details>

<details>
<summary>

## Lists

</summary>

Lists are used to store multiple items in a single variable. 

> Other possibilities for data collection are: `Tuple`, `Set` and `Dictionary`, they all have different qualities and uses.

Lists get created using `[]`:
````
a_list = ["one", "two", "three"]
````
Or by using `list()`:
````
a_list = list(("one", "two", "three"))
````
***

### Index actions

Specific values can be extracted by calling their **index** values:
```` 
a_list = ["one", "two", "three"]
print(a_list[2])

>> returns:
>> 'three'
````
> **Indexes** start from 0.

It is possible to retrieve the index from the opposite direction using `-` (**negative indexing**):
````
a_list = ["one", "two", "three"]
print(a_list[-2])

>> returns:
>> 'two'
````

A **range of indexes** can also be selected by using `:`:
````
a_list = ["one", "two", "three", "four"]
print(a_list[1:3])

>> returns:
>> ['two', 'three']
````

When removing the first value, the list will **start from the first item**:
````
a_list = ["one", "two", "three", "four"]
print(a_list[:2])

>> returns:
>> ['one', 'two']
````

The same can be done in the **opposite direction**:
````
a_list = ["one", "two", "three", "four"]
print(a_list[2:])

>> returns:
>> ['three', 'four']
````
***

### Get information
#### Length
It is possible to extract the length of a list by using `len()`:
````
a_list = ["one", "two", "three"]
print(len(a_list))

>> returns:
>> 3
````

#### Data types
**Multiple data types** can be mixed in a list:
```` 
a_list = ["one", 1, True, "two"]
````
`type()` can be used to retrieve the data type of the element:
````
a_list = ["one", 1, True, "two"]
print(a_list)

>> returns:
>> <class 'list'>
````

````
a_list = ["one", 1, True, "two"]
print(type(a_list[1]))

>> returns:
>> <class 'int'>
````
***

### Operators

Operators can also be used to test inclusion in a list:
````
a_list = ["one", 1, True, "two"]

if "one" in a_list:
   print("Yes, the value is in the list")

>> returns:
>> 'Yes, the value is in the list'
````
***
### Modification
#### Replace
Values can be replaced by indicating their index value:
````
a_list = ["one", "two", "three", "four"]
a_list[1] = 2
print(a_list)

>> returns:
>> ['one', 2, 'three', 'four']
````

#### Insert
Values can be inserted in the list by using `.insert()`
````
a_list = ["one", "two", "three", "four"]
a_list.insert(1, 2)
print(a_list)

>> returns:
>> ['one', 2, 'two', 'three', 'four']
````

#### Append
`.append()` can be used to append values at the end of the list:
````
a_list = ["one", "two", "three", "four"]
a_list.append(0)
print(a_list)

>> returns:
>> ['one', 'two', 'three', 'four', 0]
````

#### Remove
Values can be removed **by name** by using `.remove()`:
````
a_list = ["one", "two", "three", "four"]
a_list.remove("two")
print(a_list)

>> returns:
>> ['one', 'three', 'four']
````
or by **index** `.pop()`:
````
a_list = ["one", "two", "three", "four"]
a_list.pop(1)
print(a_list)

>> returns:
>> ['one', 'three', 'four']
````
`.clear()` removes all values from the list:
````
a_list = ["one", "two", "three", "four"]
a_list.clear()
print(a_list)

>> returns:
>> []
````

`del` deletes the complete list:
````
a_list = ["one", "two", "three", "four"]
del a_list
````
***
### Sort
`.sort()` can be used to sort the list alphanumerically:
````
a_list = ["one", "three", "four", "two"]
a_list.sort()
print(a_list)

>> returns:
>> ['four', 'one', 'three', 'two']
````
or numerically:
````
a_list = [0, 2, 3, 1]
a_list.sort()
print(a_list)

>> returns:
>> [0, 1, 2, 3]
````

The list can also be reversed by using `reverse = True` as part of `.sort()`:
````
a_list = [0, 2, 3, 1]
a_list.sort(reverse = True)
print(a_list)

>> returns:
>> [3, 2, 1, 0]
````
`.reverse()` can be used independently to **reverse** a list:
````
a_list = [0, 1, 2, 3]
a_list.reverse()

>> returns:
>> [3, 2, 1, 0]
````
***
### Summary of list methods

| Method | Description |
| -- | -- |
| append() | Adds an element at the end of the list | 
| clear() | Removes all the elements from the list | 
| copy() | Returns a copy of the list | 
| count() | Returns the number of elements with the specified value | 
| extend() | Add the elements of a list (or any iterable), to the end of the current list | 
| index() | Returns the index of the first element with the specified value | 
| insert() | Adds an element at the specified position | 
| pop() | Removes the element at the specified position | 
| remove() | Removes the item with the specified value | 
| reverse() | Reverses the order of the list | 
| sort() | Sorts the list | 

</details>

<details>
<summary>

## Loops

</summary>

### "For" loops
A `for` loop is used to iterate over sequences (such as _lists_, _tuple_, _dictionaries_, or _strings_). The general syntax is:

````
for item in sequence:
  # action to perform
````
***

#### Based on length of item

It can be used based on the **length of the item**, for example based on the length of a _string_:
````
for x in "Hello":
  print(x)

>> returns:
>> H
>> e
>> l
>> l
>> o
````
or of a _list_:

````
a_list = ["one", "three", "four", "two"]
for x in a_list:
  print(x)

>> returns:
>> one
>> three
>> four
>> two
````
***

#### Based on range

The loop can also be based on a **specified range**. This will return a number based on the range selected:
````
a_list = ["one", "three", "four", "two"]
for i in range(len(a_list)):
  print(i)

>> returns:
>> 0
>> 1
>> 2
>> 3
````
The number can be used to select a specific item:
````
a_list = ["one", "three", "four", "two"]
for i in range(len(a_list)):
  print(a_list[i])

>> returns:
>> one
>> three
>> four
>> two
````
***
### Loop control
`break` can be used to stop a loop whenever a condition is satisfied. For example, this loop will stop when i reaches 5:
````
for i in range(10):
    if i == 5:
        break
````
`continue` allows to skip a specific value based on a condition:
````
for i in range(5):
    if i == 2:
        continue
    print(i)

>> returns:
>> 0
>> 1
>> 3
>> 4
````

***
### "While" loops

`while` loops run until a specific conditional is satisfied, for example:

````
a_list = ["one", "three", "four", "two"]
i = 0
while i < len(a_list):
  print(a_list[i])
  i = i + 1 # This line will increase i by 1 with every iteration

>> returns:
>> one
>> three
>> four
>> two
````

***
### "Enumerate" Loops
Loops using `enumerate` allow getting both an index and its value on the list. This is an example with **value**:
````
for index, value in enumerate(["one", "two", "three"]):
  print(value)

>> returns:
>> one
>> two
>> three
````
This is an example with **index**:
````
for index, value in enumerate(["one", "two", "three"]):
  print(index)

>> returns:
>> 0
>> 1
>> 2
````
***

</details>

<details>
<summary>

## Functions

</summary>

Functions are used to **bundle** a set of instructions. This is useful for carrying out specific tasks repeatedly.

This is an example of a syntax for the **creation** and **use** of a function:
````
def greet_user(name):
    message = f"Hello, {name}! Welcome back."
    return message

greeting = greet_user("Alice")
print(greeting)

>> returns:
>> Hello, Alice! Welcome back.
````

This syntax explained:


1. `def` opens up the function. 
2. It is followed by the name that will be assigned to the specific function (_greet_user()_ in this case). 
3. Inside of `()` the required `inputs` are specified (_name_ in this case).
````
def greet_user(name):
`````

4. The action is specified after `:`.
````
    message = f"Hello, {name}! Welcome back."
````
5. `return` is used to specify the output of the function.
````
    return message
````
6. The function is called by writing its _name_ and `()`. The inputs required go inside the `()`.
````
greeting = greet_user("Alice")
````
</details>

<details>
<summary>

## RhinoCommon & Other Modules

</summary>

### Modules
A Python module is a **collection of tools** for specific actions. Some of the libraries available in Python are:

| Library | Description |
| -- | -- |
| [math](https://docs.python.org/3/library/math.html) | Provides mathematical operations |
| ghpythonlib.components | Contains the tools of the Grasshopper components |
| [Rhino.Geometry](https://developer.rhino3d.com/api/rhinocommon/namespace/rhino.geometry/) | part of "RhinoCommon" tools, provides geometry types related to Rhino's API |
| [rhinoscryptsyntax](https://developer.rhino3d.com/api/RhinoScriptSyntax/) | provides a simpler set of Python functions that make common Rhino operations easier to perform |

`RhinoCommon` is the programming interface (API) that allows you to access and control Rhino's functionality through code.

***
#### Loading

Libraries can be **loaded** using `import`:
````
import math
````
or assign another name using `as`:
````
import Rhino.Geometry as rg
````

This makes them available in the code. 
***

#### Calling tools

After they are loaded, they can be **called** by writing their name:
````
import math

math.sqrt(2)
````
The interface provides hints after typing `.`:

<image src=https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/Python_Libraries_Hints.png width="600">

***

### RhinoCommon

RhinoCommon works similarly to the Grasshopper components. It contains multiple **classes** (function categories) and under them **functions**.

For example, this is how a point gets generated:
<image src=https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/Python_RhinoCommon_circle.png>

In this case:
1. `rg.Point3d()` creates a point, inside `x`, `y` and `z` get indicated.
2. `rg.Circle()` creates a circle. The previously created point is used as input, along with the desired radius.
3. The component in Grasshopper should contain the output's name for it to output the geometry.

The classes and functions in RhinoCommon also provide hints for the `inputs` required after creating the `(`:
<image src=https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/python_RhinoCommon_hints.png width="600">

***

#### Structure



</details>

Some of the images and information in this section come from the [Rhino Developer Documentation](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/) or from the sites listed at the beginning of the page.