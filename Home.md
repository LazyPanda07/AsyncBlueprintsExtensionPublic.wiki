Welcome to the AsyncBlueprintsExtensionPublic wiki!

# How to use
* Create new Blueprint class from one of async tasks classes. It depends on how long your task is execute.  
Available classes is ```ShortAsyncTask```(uses thread pool), ```LongAsyncTask```(uses separate thread), ```InfiniteAsyncTask```(uses separate thread, repeatedly calls Execute method)  
![image](https://user-images.githubusercontent.com/40473939/164915410-1fd732cf-2f74-4deb-b0ab-27cbdbedecb9.png)
* Implement ```Execute``` method  
![image](https://user-images.githubusercontent.com/40473939/164915546-ba0901aa-1a11-4949-96e2-105da5fee66b.png)
* If you want to use ```Create And Run Stateless/Stateful Async Task``` you can also implement ```Initialization``` method to initialize task before run.
* Now you can run your task by using one of next functions: [[Run Stateless Async Task|Reference#run-stateless-async-task]], [[Run Stateful Async Task|Reference#run-stateful-async-task]], [[Create and Run Stateless Async Task|Reference#create-and-run-stateless-async-task]], [[Create and Run Stateful Async Task|Reference#create-and-run-stateful-async-task]] (in [[Run Stateless Async Task|Reference#run-stateless-async-task]], [[Run Stateful Async Task|Reference#run-stateful-async-task]] functions you must save task variable that passes in this functions to prevent being garbage collected)
* **IMPORTANT!** Before closing or stopping game you must call [[Stop Tasks|Reference#stop-tasks]]. It is important because you need to wait every task to prevent crash. You can call [[Stop Tasks|Reference#stop-tasks]] in ```GameMode``` or if you making a multiplayer game in ```GameState``` in ```Event End Play```.  
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/38a676c5-d74e-4fda-b170-3aaffa6c4eff)

# Thread Pool
By default plugin use GThreadPool. After some tests I found that GThreadPool run task in main thread if you queued more tasks than threads in GThreadPool. And now you can create your custom thread pool by calling ```Create Thread Pool``` function.  
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/e4a1456b-7260-4660-8a26-f45fd904c168)  
After that all your tasks will be running in that thread pool. You can destroy thread pool with waiting all tasks by calling ```Destroy Thread Pool``` function.  
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/d1191155-a5e8-46b7-8b2f-d0b95d76523b)  
You can also recreate thread pool with waiting all tasks by calling ```Create Thread Pool``` function.
