> Here you can find a summary on the use of Python in Grasshopper.
>
> Additional information on the [Interface](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/) and [RhinoCommon API](https://developer.rhino3d.com/api/rhinocommon/) can be found in these links.
>
<details>
<summary>

## <img src="https://static.food4rhino.com/cdn/farfuture/rv63dT27jZmerqn1AcJHwcHjxEKK5WHvaEOnzhbcLQc/mtime:1680615381/sites/default/files/public/users-files/mcneeleurope/app/pythonlogo.png" width="30"> Interface

</summary>

> The `Python` component can be found under the _Maths_ menu. The **Script Editor** window opens up when double-clicking the component.
<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Menu.png"> 
</details>

<details>
<summary>

## Inputs & Outputs

</summary>

> The `Inputs` can be **added** by zooming in on the component and clicking on the addition signs, **renamed** by double-clicking and adding the name in the text section.
>
> Different **Type Hints** and **Access** options can also be selected. This will modify how the input will be processed by the component.
>
> **Type Hints** are used to select types of elements. This includes _booleans_, _Point3D_, _Plane_, _string_ and other elements types available in Grasshopper.

The **Access** types available are:
| Access  | Description |
| ------------- | ------------- |
| Item | Every data item will be treated individually. |
| List | The data will be treated as a list structure. (Every branch will transform into a sublist.) |
| Tree | The data will be treated as a GH tree. The data structure will be kept. |

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/Python_Inputs.png"> 

> The `out` output functions as a **Standard Output/Error** parameter option. It displays the information that is **printed**, the **errors** or the type of information generated while running the code.


</details>

Some of the images and information included in this section come from the [Rhino Developer Documentation](https://developer.rhino3d.com/guides/scripting/scripting-gh-python/) website.