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

### out

The `out` output functions as a **Standard Output/Error** parameter option. It displays the information that is **printed** with `print()`, the **errors**, and other information generated while running the code. It can also be **disabled** by double-clicking on the output and deselecting the _out_ option.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Out.png"> 

> `print()` is a common function in Python. It is used to print a specified message on the screen. It is useful to visualize any type of information used in the code.

</details>

<details>
<summary>