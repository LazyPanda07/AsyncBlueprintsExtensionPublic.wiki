## Lifecycle
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/4108488d-3722-47e1-80fc-43f2b27df185)

## Outer
Outer is a object that prevent async tasks for being garbage collected. Any async task can be run or create with ```Async Task Manager```, that manager is singleton and exist all game time. If your task may exist without other objects you can set Outer of task to ```Async Task Manager```.\
If outer implements ```GetWorld``` such as any spawned ```Actor``` async task can interact with world(spawn or get actor or get access to ```GameInstance```).\
Most world functions(GetAllActorsOfClass, SpawnActorFromClass) must be called in game thread.\
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/b5de2ca5-604f-4092-be42-1cc86ef45f97)


## Stop Tasks
Before closing or stopping game you must call [[Stop Tasks|Reference#stop-tasks]]. It is important because you need to wait every task to prevent crash. You can call [[Stop Tasks|Reference#stop-tasks]] in ```GameMode``` or if you making a multiplayer game in ```GameState``` in ```Event End Play```.  
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/38a676c5-d74e-4fda-b170-3aaffa6c4eff)