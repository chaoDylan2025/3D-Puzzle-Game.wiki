Our main views will be the ContentView, LevelSelection view, and GameView. We will also need a LevelViewModel, which will be an environment object that stores important variables like the level to display, whether the player has won or not, and whether to show the level or not.
Here is the code for the level view model:
```
import SwiftUI

class LevelViewModel: ObservableObject {
    @Published var showLevel: Bool = false // Shows level in ContentView
    @Published var contentViewColor: Color = Color.white // Changes color of ContentView's ZStack
    @Published var sceneToDisplay: String = "" // Contains level to display
    @Published var playerWon: Bool = false // True if the player has won the level
}
```
Next, we'll outline the GameView. We'll need to make a wrapper class for the SceneView so we can add some extra functionality. We'll fill in the rest of the code and provide explanation later.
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

struct SceneViewWrapper: UIViewRepresentable {
    @EnvironmentObject var level: LevelViewModel
    
    func makeUIView(context: Context) -> SCNView {
       
    }
    
    func updateUIView(_ uiView: SCNView, context: Context) {}
    
    func makeCoordinator() -> Coordinator {
        Coordinator(sceneToDisplay: level.sceneToDisplay, level: level)
    }

    class Coordinator: NSObject {
        init (sceneToDisplay: String, level: LevelViewModel) {
           
        }

        @objc func handlePan(_ gesture: UIPanGestureRecognizer) {
            
        }
    }
}
```
As you can see, our GameView defines a SceneViewWrapper, which contains a Coordinator class. We'll get into those elements later.
The next view we'll create is the level selection screen. There is nothing SceneKit-specific here, so I'll just give you the whole file. It provides buttons that, when tapped, set the sceneToDisplay to a certain scene file name and loads the game view.
```
import SwiftUI

struct LevelSelection: View {
    let view: String
    @Binding var path: NavigationPath
    @EnvironmentObject var currentLevel: LevelViewModel
    @Environment(\.dismiss) private var dismiss
    
    let levels: [String] = ["Level 1", "Level 2", "Level 3"];
    
    var body: some View {
        ZStack{
            // Display only if user has not selected a level
            if(!currentLevel.showLevel){
                VStack (spacing: 20){
                    // Game Title
                    Text("Select a Level")
                        .font(.title)
                        .bold()
                        .padding([.top], 20)
                    Spacer()
                }
                VStack {
                    ForEach(levels, id:\.self) { level in
                        Button(level) {
                            levelSceneToDisplay(level: level, viewModel: currentLevel)
                            currentLevel.showLevel = true
                            currentLevel.playerWon = false
                        }
                        .frame(width: 60)
                        .padding(.horizontal, 50)
                        .padding(.vertical, 15)
                        .background(Color.green)
                        .foregroundColor(.white)
                        .clipShape(Capsule())
                        .padding([.top, .bottom], 20)
                    }
                }
            }
            else{
                VStack(){
                    // Top part of each level
                    VStack(){
                        VStack(){
                            if currentLevel.playerWon {
                                Text("Level Complete!")
                                Button("Back to Level Select") {
                                    currentLevel.showLevel = false
                                    currentLevel.playerWon = false
                                }
                            }
                        }
                        GameView()
                            .environmentObject(currentLevel)
                    }
                }
            }
        }
        .navigationBarBackButtonHidden(!currentLevel.showLevel ? false : true)
        .containerRelativeFrame([.horizontal, .vertical])
        .background(!currentLevel.showLevel ? Color.red.opacity(0.6): currentLevel.contentViewColor)
    }
    
    func levelSceneToDisplay(level: String, viewModel: LevelViewModel){
        switch(level){
            case "Level 1":
                viewModel.sceneToDisplay = "art.scnassets/level1.scn"
                break
            case "Level 2":
                viewModel.sceneToDisplay = "art.scnassets/level2.scn"
                break
            case "Level 3":
                viewModel.sceneToDisplay = "art.scnassets/level3.scn"
                break
            default:
                break
        }
    }
}
```
Now, we can link all the views together in ContentView:
```
import SwiftUI
import SceneKit

struct ContentView: View {
    @State private var path = NavigationPath()
    @EnvironmentObject var level: LevelViewModel
    let showMainMenu = false
    var body: some View {
        NavigationStack(path: $path) {
            ZStack{
                VStack (spacing: 60){
                    // Game Title
                    Text("3D Puzzle Game")
                    .font(.largeTitle)
                    .bold()
                    .navigationBarTitleDisplayMode(.inline)
                    .padding([.top, .bottom], 100)
                    
                    Button("Play"){
                        path.append("Play")
                    }
                    .frame(width: 60)
                    .padding(.horizontal, 50)
                    .padding(.vertical, 15)
                    .background(Color.green)
                    .foregroundColor(.white)
                    .clipShape(Capsule())
                    .navigationDestination(for: String.self){ view in
                        if(view == "Play"){
                            LevelSelection(view: view, path: $path)
                        }
                    }
                }
            }
            .containerRelativeFrame([.horizontal, .vertical])
            .background(Color.red.opacity(0.6))
        }
    }
}
```
Congratulations, you've set up the basic views we need for our SceneKit puzzle game. In the next section, we'll go over the GameView and how to interact with SceneKit.