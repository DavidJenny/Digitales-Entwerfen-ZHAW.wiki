> Here you can find a summary on the use of Python in Grasshopper.
>
> Additional information on the [interface](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/), [Python use of numbers, text and lists](https://docs.python.org/3/tutorial/introduction.html#) and [RhinoCommon API](https://developer.rhino3d.com/api/rhinocommon/) or a [general Python tutorial](https://www.w3schools.com/python) can be found in these links.
>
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

## <img src="https://developer.rhino3d.com/guides/scripting/scripting-gh-python/python3-component-params-zui.png" width="200"> Inputs & Outputs

</summary>

The `Inputs` can be **added** by zooming in on the component and clicking on the addition signs, and **renamed** by double-clicking and writing the name in the available text section.

***

### Input modification

Different **Type Hints** and **Access** options are available. This will modify how the input will be processed by the component.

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

### Mathematical operations

Any type of arithmetic operation can be carried out in Python.

#### Value application

The values can be used **directly** in the operations (1), assigned to **variables** (2), or assigned to the **inputs** of the component (3). 

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Math2.png">

Using variables is useful because they can be called at any point, specified with a purpose outside the component, linked to geometry in the code, and used for other functions.
 
The variables can be any word (not only letters). Previous operations can be called when assigned to a variable:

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

As in Grasshopper, the values can be specified as **integers** (`int`) or **floats** (`float`). Some functions require one or the other type; integers are also useful for removing decimal numbers. This is done with parentheses:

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

> `round` can also be used to remove the decimal numbers

***
### Text applications

Python can manipulate text (represented by the string type `str`). Strings can also be specified by adding `"` or `'`.
```` 
"This is a string"
str(This is also a string)
```` 

Multiple strings can be merged by using `+`:

```` 
s1 = "Str"
s2 = "ing"
complete_word = s1 + s2
print(complete_word)

>> returns:
>> String
````
Specific letters can also be selected by using `[]`:
````
# single letters
word = "String"
new_word = word[1] + word[3] + word[5]
print(new_word)

>> returns:
>> tig

# sets of letters
word = "String"
new_word = word[1:4]
print(new_word)

>> returns:
>> tri

# letters after
word = "String"
new_word = word[2:]
print(new_word)

>> returns:
>> ring

# letters before
word = "String"
new_word = word[:2]
print(new_word)

>> returns:
>> St
````

It is also possible to assign multiple variables in a line:

````
x, y, z = "Orange", "Banana", "Cherry"
print(y)
>> returns:
>> Orange

fruits = ["apple", "banana", "cherry"]
x, y, z = fruits
print(y)
>> returns:
>> banana
````

***

### Use of Booleans

#### Comparison operators

**Booleans** are `true` or `false` values. They are useful to evaluate variables using **comparison operators**. For example:

````
print(10 > 9)
>> returns:
>> True

print(10 == 9)
>> returns:
>> False

print(10 < 9)
>> returns:
>> False
````

Some comparison operators are:

| Operator  | Name |
| ------------- | ------------- |
| == | equal|
| != | different |
| > | greater than|
| < | smaller than |
| >= | greater than or equal to |
| <= | less than or equal to |

#### Ternary operators
It can be used to launch actions using **ternary operators** with `if`, `elif`, or `else`:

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

````
x = 5

print(x > 0 and x < 10)
>> returns:
>> True

print(x > 0 not False)
>> returns:
>> True
````

Some **logical operators** are:

| Operator  | Name |
| ------------- | ------------- |
| and | checks inclusion of both statements |
| or | inclusion of either statement |
| not | exclusion of statement |

</details>

<details>
<summary>

## Loops

</summary>

</details>

Some of the images and information included in this section come from the [Rhino Developer Documentation](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/) website or from the sites mentioned at the beginning of the page.