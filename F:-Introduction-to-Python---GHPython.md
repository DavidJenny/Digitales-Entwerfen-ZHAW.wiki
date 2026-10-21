> Here you can find a summary on the use of Python in Grasshopper.
>
> Additional information on the [Interface](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/) and [RhinoCommon API](https://developer.rhino3d.com/api/rhinocommon/) can be found in these links.
>
<details>
<summary>

## <img src="https://static.food4rhino.com/cdn/farfuture/rv63dT27jZmerqn1AcJHwcHjxEKK5WHvaEOnzhbcLQc/mtime:1680615381/sites/default/files/public/users-files/mcneeleurope/app/pythonlogo.png" width="30"> Interface

</summary>

The **Python** component can be found under the _Maths_ menu. 

The **Script Editor** window opens up when `double-clicking` the component. To run scripts you can press the `play button` or `F5`.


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

## Basic functions

</summary>

### Mathematical operations

Any type of mathematical operations can be carried in Python.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Math1.png" width="500">

The values can be directly written as in the example above, or assigned to parameters:

```
a = 3
b = 2
c = a + b
```
or defined as input from outside of the component:

</details>

Some of the images and information included in this section come from the [Rhino Developer Documentation](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/) website.