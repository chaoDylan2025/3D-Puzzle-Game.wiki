In this part of the tutorial, we'll create the GameView that displays the scenes and manages the objects within them. Before we do that, however, you need to create the level scene files in the art.scnassets folder. In order for the following code to work, your puzzle piece objects will need to be named 'piece-xx', where 'xx' is shorthand for the piece's position in the complete puzzle (ex. 'tl' for top-left, 'cr' for center-right, etc...). There are plane objects as well with corresponding names 'plane-xx'. This is how we set it up so placement detection works for our code, but you might think of a different way to do implement it.

The above information is just if you want to set up the project to work like ours. You can ignore it and still learn about SceneKit by following the rest of the tutorial.

## Setting up the GameView
The base outline of the GameView looks like this:
```
import SwiftUI
import SceneKit

struct GameView: View {
    @EnvironmentObject var level: LevelViewModel
    var sceneViewWrapper = SceneViewWrapper()
    
    var body: some View {
        sceneViewWrapper
    }
}

// The SceneViewWrapper returns a SceneView but adds additional functionality,
// like tap and drag movement, position snapping, and level complete detection
struct SceneViewWrapper: UIViewRepresentable {
    @EnvironmentObject var level: LevelViewModel
    
    func makeUIView(context: Context) -> SCNView {
        // Create the scene, scene view, and load the level scene to display
        let sceneView = SCNView()
        let scene = SCNScene(named: level.sceneToDisplay)

        // Set the scene options
        sceneView.scene = scene
        sceneView.allowsCameraControl = true
        sceneView.autoenablesDefaultLighting = true
        sceneView.antialiasingMode = .multisampling4X
        sceneView.preferredFramesPerSecond = 60

        // Create a PanGestureRecognizer that works with the Coordinator class and
        // calls the Coordinator.handlePan function
        let panGesture = UIPanGestureRecognizer(
            target: context.coordinator,
            action: #selector(Coordinator.handlePan(_:))
        )

        // Add the gesture recognizer to the scene view
        sceneView.addGestureRecognizer(panGesture)
        // Add the scene view to the coordinator
        context.coordinator.sceneView = sceneView
        // Return the modified scene view
        return sceneView
    }
    
    func updateUIView(_ uiView: SCNView, context: Context) {}
    
    func makeCoordinator() -> Coordinator {
        Coordinator(sceneToDisplay: level.sceneToDisplay, level: level)
    }

    // The Coordinator acts as a middleman between the gesture recognizer and scene view
    // It handles dragging and snapping, and win detection
    class Coordinator: NSObject {
        weak var sceneView: SCNView?
        var selectedNode: SCNNode?
        var lastHitPosition: SCNVector3?
        var tagPairs: [String : String] = [:]
        var sceneToDisplay: String
        var level: LevelViewModel

        // Dictionary to store level file names and their associated puzzle piece counts
        let levelPieceCounts: [String : Int] = [
            "art.scnassets/level1.scn" : 4,
            "art.scnassets/level2.scn" : 4,
            "art.scnassets/level3.scn" : 9
        ]
        
        init (sceneToDisplay: String, level: LevelViewModel) {
            self.sceneToDisplay = sceneToDisplay
            self.level = level
        }

        // Given the gestureRecognizer, handles the start, change, and end state of the gesture
        @objc func handlePan(_ gesture: UIPanGestureRecognizer) {
            
        }

        // Helper function for getting x/z distance between 2 objects
        func getDistance(pos1: SCNVector3, pos2: SCNVector3) -> Float {
            return sqrt(pow(pos2.x - pos1.x, 2) + pow(pos2.z - pos1.z, 2))
        }

        // Function to reset the level to the start state
        func resetLevel() {
            tagPairs = [:]
            selectedNode = nil
            lastHitPosition = nil
        }
    }
}
```
The default SCNView is not very flexible when it comes to gesture recognition, so we create a wrapper class that adds in functionality. In the `makeUIView` function we create the `SCNView` and `SCNScene`. We set the SCNView's scene and other various options, such as allowing camera control, enabling default lighting, setting the antialiasing mode, and setting the preferred FPS to 60.

Then, we create a `UIPanGestureRecognizer` called panGesture that works with the `coordinator` object. The Coordinator acts as a middleman between the SceneViewWrapper and the UIPanGestureRecognizer, and contains the function that handles the pan gesture, `handlePan`.

We then add the gesture recognizer to the scene, add the scene view to the coordinator, and return the resulting scene view to be displayed.

The `makeCoordinator` function ensures the Coordinator class is created with the desired instance variables.

Now we'll move on to the Coordinator class.

```
class Coordinator: NSObject {
        weak var sceneView: SCNView?
        var selectedNode: SCNNode?
        var lastHitPosition: SCNVector3?
        var tagPairs: [String : String] = [:]
        var sceneToDisplay: String
        var level: LevelViewModel

        // Dictionary to store level file names and their associated puzzle piece counts
        let levelPieceCounts: [String : Int] = [
            "art.scnassets/level1.scn" : 4,
            "art.scnassets/level2.scn" : 4,
            "art.scnassets/level3.scn" : 9
        ]
        
        init (sceneToDisplay: String, level: LevelViewModel) {
            self.sceneToDisplay = sceneToDisplay
            self.level = level
        }
```
* sceneView holds the SCNView created in the SceneViewWrapper
* selectedNode is the SCNNode (3D object) that is currently being moved by the user
* lastHitPosition is a SCNVector3 that stores the last hit position of the pan gesture
* tagPairs stores the node names of the planes and puzzle pieces within our current level scene
* sceneToDisplay is the scene file name of the current level we are displaying
* level is the LevelViewModel so we can share information about game state to other parts of the UI
* levelPieceCounts is a dictionary of level scene file names and their corresponding number of puzzle pieces
* We initialize the values of `sceneToDisplay` and `level` in the constructor

Let's move on to the `handlePan` function, which uses built-in SceneKit functions to determine what object the user is dragging and which plane to snap it's position to.

First, we'll create 2 helper functions for calculating distance and resetting the level:
```
// Helper function for getting x/z distance between 2 objects
func getDistance(pos1: SCNVector3, pos2: SCNVector3) -> Float {
    return sqrt(pow(pos2.x - pos1.x, 2) + pow(pos2.z - pos1.z, 2))
}

// Function to reset the level to the start state
func resetLevel() {
    tagPairs = [:]
    selectedNode = nil
    lastHitPosition = nil
}
```