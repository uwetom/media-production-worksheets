
# Track a plane

Previously we have learnt how to use a marker image to presisely place a 3D object in a scene.

In this worksheet we will detect flat surfaces and allow the user to place object where they touch the screen.

## 1. Create new scene

You can carry on from last weeks worksheet, or make a new AR project like you did last week.

- Create a new empty scene.

- Add an **XR Origin** and **AR Session** (hint: right click in the hierarchy and choose XR)

![Add xr and ar session](images/xr_ar_session.jpg)

- Save the scene.

## 2. AR Plane manager

The XR Origin object helpfully already contains an **AR Plane Manager** to detect surfaces, we just need to add the plane prefab so we can see them.

[<img src="images/yellow_planes.jpg">](https://uwe.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=60611e68-da8d-44c8-93d1-b51900fa80a0)

## 3. Create Prefab

We want to create a new object in our AR scene when the user touches the screen.

First we need to make a object

Download this flower Fbx file and add it to your assets folder

[flower.fbx](assets/flower.fbx)

(download raw file)

Create a new empty object, add the flower as a child and turn it into a prefab

[<img src="images/flower.jpg">](https://uwe.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=97e5ce79-dbc7-418f-82da-b51901056517)


## 4. Touch script

Now that we have our object,  we need a script to detect when a user touches the screen and create a new flower at that location.

- Make a new script called "ARTouch" and save it in a scripts folder

- Delete the start function

First we need to detect when the screen is touched and store the 2D position.

- Add this to the Update function

```
Vector2 position;

// Touchscreen
if (Touchscreen.current != null &&
    Touchscreen.current.primaryTouch.press.wasPressedThisFrame)
{
    position = Touchscreen.current.primaryTouch.position.ReadValue();
}
```

We also need this to work in the simulator so need the mouse click location as well

- Also add this to the Update function

```
 // Mouse / AR Simulator
else if (Mouse.current != null &&
         Mouse.current.leftButton.wasPressedThisFrame)
{
    position = Mouse.current.position.ReadValue();
}else{
    return;
}
```

We can now create a raycast from the screen into the 3D scene and see if it hits anything. 

If it hits the AR plane, instantiate a new object at that location

First we need a reference to the raycastManager

- Add this to the top of your class

```
  public ARRaycastManager raycastManager;
```

- Next add this code to the update function

```
// list to contain raycast hits
 List<ARRaycastHit> hits = new List<ARRaycastHit>();

// check if raycast hits ar plane
if (raycastManager.Raycast(
    position,
    hits,
    TrackableType.PlaneWithinPolygon))
{
// create new prefab
    Instantiate(
        raycastManager.raycastPrefab,
        hits[0].pose.position,
        hits[0].pose.rotation
    );
}
```

Finally, make sure you have imported all the librarys we are using

- add this to the top of your file, above the class

```
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;
```

Here is the completed script

```
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;

public class ARTouch : MonoBehaviour
{
    public ARRaycastManager raycastManager;

    void Update()
    {
        Vector2 position;

        // Touchscreen
        if (Touchscreen.current != null &&
            Touchscreen.current.primaryTouch.press.wasPressedThisFrame)
        {
            position = Touchscreen.current.primaryTouch.position.ReadValue();
        }

        // Mouse / AR Simulator
        else if (Mouse.current != null &&
                 Mouse.current.leftButton.wasPressedThisFrame)
        {
            position = Mouse.current.position.ReadValue();
        }

        else
        {
            return;
        }

        List<ARRaycastHit> hits = new List<ARRaycastHit>();

        if (raycastManager.Raycast(
            position,
            hits,
            TrackableType.PlaneWithinPolygon))
        {
            Instantiate(
                raycastManager.raycastPrefab,
                hits[0].pose.position,
                hits[0].pose.rotation
            );
        }
    }
}
```

Now that we have the scrip add it to your 

## 5. Raycast

As you can see, the script references the **raycastManager**, helpfully, the XR Origin contains this component, we just need to hook everything up

- Drag the script onto the XR Origin object so that it appears bellow the raycast manger

- Drag you new Flower prefab into the **Raycast Prefab** slot

![ar raycast component](images/ar_raycast.jpg)

## 6. Test

You can now test the scene in the simulator and on a real device to check it all works

## 7. Optional - Hide plane

Once your user has added a flower to the ground you may want to hide the original plane.

- Add a new function in your script to hide all AR planes

```
void HidePlanes()
{
    foreach (var plane in FindObjectsByType<ARPlane>(FindObjectsSortMode.None))
    {
        plane.GetComponent<ARPlaneMeshVisualizer>().enabled = false;
        plane.GetComponent<MeshRenderer>().enabled = false;
        plane.GetComponent<LineRenderer>().enabled = false;
    }
}
```

- Call the function after you instantiate a new object

```
// Existing code
Instantiate(
                raycastManager.raycastPrefab,
                hits[0].pose.position,
                hits[0].pose.rotation
            );
 ///
 
 HidePlanes();
            
```

## 8. Optional - Randomise

Each time a flower is created, randomise the scale so they all look different.

- Create a variable to hold the newly instantiated object

```
GameObject obj =  Instantiate(
                raycastManager.raycastPrefab,
                hits[0].pose.position,
                hits[0].pose.rotation
            );
```

- Randomise the scale of the object  within a range

```
float randomScale = Random.Range(0.5f, 1.5f);
obj.transform.localScale *= randomScale;
```

The object will be scaled from the origin, in the case of the flower this should be at the base so it always stays on the ground.


## Asset References

flower model
[https://skfb.ly/6SqTA](https://skfb.ly/6SqTA)
