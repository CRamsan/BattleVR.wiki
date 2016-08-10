## Code Format

Currently the code uses the default code format for C# in Visual Studio. This is an example of how a class would look.

    using UnityEngine;
    
    /// <summary>
    /// </summary>
    public class DemoClass : MonoBehaviour
    {
        /// <summary>
        /// This is a template method.
        /// </summary>
        /// <param name="arg1"></param>
        public void TestMethod(Argument arg1)
        {
        }
    }

## Code Design

The code of this project is divided in four folders Controllers, Debug, Interfaces and Managers.

### Controllers

The controllers classes will provide functionality to GameObjects. Usually the controller classes will directly affect the behavior of the GameObject and most of it's logic will be in the Update method. Examples of this kind of classes are AIPlayerController, ProjectileController and CameraController. 

### Debug

Scripts in the Debug folder are classes that are used during development to provide some quick functionality. Code here is not very well managed and can be messy. 

### Interfaces

Interfaces in this folder are used to implement the delegation pattern between GameObjects.

### Managers

Manager classes are used to provide functionality that is usually independent of any GameObject in particular and they do not directly interact with GameObjects either. For example things like the network state or the UI are managed by using "Manager" classes because they do not need a class executing code in every frame to determine their state, instead they will use callbacks to report state changes. You can also find classes that provide functionality without having to exist attached to a GameObject, the InputManager for example. 