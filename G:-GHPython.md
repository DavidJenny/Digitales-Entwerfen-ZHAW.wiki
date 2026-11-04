> Here you can find a summary on the use of Python in Grasshopper.
>
> Additional information on the interface, application of Python in Grasshopper and general Python applications can be found in these links:
> * [Python-Grasshopper Interface (from: Rhino3d)](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/), 
> * [RhinoCommon API (from: Rhino Developer)](https://developer.rhino3d.com/api/rhinocommon/)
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

### Output modification

The names and hints of outputs can be specified in the same way. The variable must be declared as an output to be extracted from the component.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/Python_Outputs_Preview.png">

***

### out

The `out` output functions as a **Standard Output/Error** parameter option. It displays the information that is **printed** with `print()`, the **errors**, and other information generated while running the code. It can also be **disabled** by double-clicking on the output and deselecting the _out_ option.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Out.png"> 

> `print()` is a common function in Python. It is used to print a specified message on the screen. It is useful to visualize any type of information used in the code.

</details>

<details>
<summary>

## Value application
</summary>

The variables can be any word (not only letters).

When used in Grasshopper, values can be used **directly** in the line (1), assigned to **variables** (2), or assigned to the **inputs** of the component (3). 

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Math2.png">

Using variables is useful because they can be called at any point, specified with a purpose outside the component, linked to geometry in the code, and used for other functions.

***
</details>

<details>
<summary>

## <img src="https://developer.rhino3d.com/api/rhinocommon/assets/logo-dark.svg" width=30> RhinoCommon & Other Modules

</summary>

### Modules
A Python module is a **collection of tools** for specific actions. Some of the libraries available in Python are:

| Library | Description |
| -- | -- |
| [math](https://docs.python.org/3/library/math.html) | Provides mathematical operations |
| ghpythonlib.components | Contains the tools of the Grasshopper components |
| [Rhino.Geometry](https://developer.rhino3d.com/api/rhinocommon/namespace/rhino.geometry/) | part of "RhinoCommon" tools, provides geometry types related to Rhino's API |
| [rhinoscryptsyntax](https://developer.rhino3d.com/api/RhinoScriptSyntax/) | provides a simpler set of Python functions that make common Rhino operations easier to perform |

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

`RhinoCommon` is the programming interface (API) that allows you to access and control Rhino's functionality through code.

Its namespace (category of tools) `Geometry`, allows manipulating geometry.

It can be imported as:
````
import Rhino.Geometry
````

#### Geometric types & Structure

The **geometric types** include all elements present in Rhino, such as: Arc, Box, Brep, Circle, Point3d. 

Specific variables (additional information) or functions are related to each element type. These can be extracted or called on top of the element.

<image align="center" src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/Python_RhinoCommon_structure.png">

***

#### Application Example
For example, this would be an option to generate a circle:
<image src=https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/Python_RhinoCommon_circle.png>

In this case:
1. `rg.Point3d()` creates a point, inside `x`, `y` and `z` get indicated.
2. `rg.Circle()` creates a circle. The previously created point is used as input, along with the desired radius.
3. The component in Grasshopper should contain the output's name for it to output the geometry.

The classes and functions in RhinoCommon also provide hints for the `inputs` required after creating the `(`:
<image src=https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/python_RhinoCommon_hints.png width="600">

***
</details>

