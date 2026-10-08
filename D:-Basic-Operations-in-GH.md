> Here you can find a summary of basic Grasshopper operations.
>
> Additional information on the use of specific components can be found in [Grasshopper Docs](https://grasshopperdocs.com/categories/core-grasshopper.html).
>

<details>
<summary>

## <img src="https://docs.mcneel.com/rhino/8/help/en-us/image/command_icons/grasshopper.png" width="30"> Component logic
</summary>
<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/component_logic.png"> 

</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/input_button.png" height="40"> Data inputs
</summary>
<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/data_inputs.png"> 
</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/primitives_button.png" height="40"> Primitives
</summary>

https://github.com/user-attachments/assets/ec00db05-74f5-49e8-96a4-be11449909b6

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/basic_geometry.png"> 
</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/vector_button.png" height="40"> Vectors
</summary>

> A vector is a quantity that has both size and direction. _- Cambridge Dictionary _
> In Grasshopper, vectors are controlled through a **direction **controlled with coordinates and a **length** (or amplitude).
> They are used to move elements around the modelling space.

https://github.com/user-attachments/assets/b76f3e97-024a-4003-843f-c53b0332870f

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/vectors.png">
</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/plane_button.png" height="40"> Planes
</summary>

> Planes can be thought of as a zero-based, one-dimensional list containing four elements: the plane’s **origin** (point3D), the plane’s **X axis direction** (vector3d), the plane’s **Y axis direction** (vector3d), and the plane’s **Z axis direction** (vector3d) _(Rhino Developer Forum)_
>
> This information can get extracted from them, and they can be manipulated with movement and rotation. 
>
> Planes are helpful to use as the base for the creation of geometry.

### plane modification
https://github.com/user-attachments/assets/6decad08-02a5-4bf5-a631-04da1fa61d64

### planes + lines
> Planes can also be created along lines and curves.

https://github.com/user-attachments/assets/ed984f5a-ae3f-42bd-a26d-0ed8c7af0224

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/planes.png">
</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/curves_button.png" height="40"> Curves
</summary>

| Type  | Description |
| ------------- | ------------- |
| Line | Formed by connecting 2 points. |
| Polylines / Degree 1 Curves  | Formed by straight segments connecting points directly from start to finish. |
| Interpolated Curve  | Smooth curve calculated to pass directly through a user-defined series of input points. |
| NURBS Curve | A flexible mathematical curve defined by a degree, a set of weighted control points, and a knot vector. |

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/curves.png">

> It is possible to divide curves by **quantity of points** or by **distance**.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/GrasshopperBasics_Curve_Division.png">

</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/surface_button.png" height="40"> Surfaces
</summary>

> It is also possible to `Evaluate Surface` and extract `Iso Curve` in Grasshopper.
> `Evaluate Surface` allows extracting information: position, frame, and orientations (_Normal_, _U direction_, _V direction_) at a specific parameter.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/GrasshopperBasics_Surface_Evaluate.png">

***

> These are some **Surface** operations available.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/surfaces.png"> 
</details>

<details>
<summary>

## <img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki%20assets/array_button.png" height="40"> Arrays
</summary>

> `Arrays` allow aligning and multiplying geometry in different ways. The components also provide the the _transformation_ or _vector_ information.

<img src="https://github.com/DavidJenny/Digitales-Entwerfen-ZHAW/blob/main/wiki assets/RhinoBasics_Arrays.png">

</details>