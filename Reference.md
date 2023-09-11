## Run Stateless Async Task
### Syntax
![image](https://user-images.githubusercontent.com/40473939/164916688-6cded956-6d18-49fc-aff8-bbb8ed4ccef2.png)
### Parameters
```Task``` Object reference of AsyncTask subclass  
  
```Callback``` Called after task is completed. Delegate without parameters


## Run Stateful Async Task
### Syntax
![image](https://user-images.githubusercontent.com/40473939/164916838-aad183c2-7d22-4f4a-897a-f6ae7c8bf65f.png)
### Parameters
```Task``` Object reference of AsyncTask subclass  
  
```Callback``` Called after task is completed. Delegate with ```Task``` as parameter


## Create And Run Stateless Async Task
### Syntax
![image](https://user-images.githubusercontent.com/40473939/164916254-f916f20a-643e-4177-9b0e-0186e8e07949.png)
### Parameters
```Task Class``` Class reference of AsyncTask subclass  
  
```Callback``` Called after task is completed. Delegate without parameters


## Create and Run Stateful Async Task
### Syntax
![image](https://user-images.githubusercontent.com/40473939/164916953-84411fae-b8c9-487a-85f2-1b194aece2c2.png)
### Parameters
```Task Class``` Class reference of AsyncTask subclass  
  
```Callback``` Called after task is completed. Delegate with ```Task``` as parameter


## Run Stateful Async Task with Manager
### Syntax
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/590fd497-e818-4f43-854b-05b7fd2c978e)
### Parameters
```Task``` Object reference of AsyncTask subclass  
  
```Callback``` Called after task is completed. Delegate with ```Task``` as parameter


## Run Stateless Async Task with Manager
### Syntax
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/817788e9-b72d-4e00-8a96-8278d3d8f8d2)
### Parameters
```Task``` Object reference of AsyncTask subclass  
  
```Callback``` Called after task is completed. Delegate without parameters


## Create Async Task
### Syntax
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/73b8d0c6-91b9-43bf-acdc-2cf612c763fa)
### Parameters
```Class``` Class reference of AsyncTask subclass\
\
```Outer``` Owner of the constructed async task\
### Output
```Result``` AsyncTask object reference
### Notes
Works same way as ```Construct Object from Class```


## Run on Game Thread
### Syntax
![image](https://user-images.githubusercontent.com/40473939/164922529-675c4b55-0b85-46dc-acba-b875b978af14.png)
### Parameters
```Delegate``` Function that executes in main game thread


## Sleep
### Syntax
![image](https://user-images.githubusercontent.com/40473939/165996775-fb9b0c8a-bfa5-4808-8f51-092326e03ad0.png)
### Parameters
```Seconds``` Block non-main thread for this number of seconds


## Wait
### Syntax
![image](https://user-images.githubusercontent.com/40473939/165997060-406ce0bc-9502-41bc-845a-f14ed4e66469.png)
### Parameters
```Seconds``` Block non-main thread for this number of seconds


## Get Current Thread Id
### Syntax
![image](https://user-images.githubusercontent.com/40473939/165997229-dc27b58a-d6c2-49ce-9768-26f3ab36057c.png)
### Output
```Thread Id``` Current thread id


## Get Current Thread Name
### Syntax
![image](https://user-images.githubusercontent.com/40473939/165997366-0a92381f-5d28-4139-af2d-bd221d9c0d5b.png)
### Output
```Thread Name``` Current thread name. May returns empty string if thread has no name


## Make Async Task
### Syntax
![image](https://user-images.githubusercontent.com/40473939/164918578-868dcfb0-686d-4daf-aa57-19a00aef731c.png)
### Parameters
```Task Class``` Class reference of AsyncTask subclass  
  
```Outer``` Owner of the constructed async task
### Output
```Result``` AsyncTask object reference
### Notes
**Deprecated**, use [Create Async Task](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/wiki/Reference#create-async-task)


## Stop tasks
### Syntax
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/38a676c5-d74e-4fda-b170-3aaffa6c4eff)


## Is World Available
### Syntax
![image](https://github.com/LazyPanda07/AsyncBlueprintsExtensionPublic/assets/40473939/c277cb01-744a-4441-9b08-8379d876abe2)
### Output
```Return Value``` Returns true if async task can interact with world. Most world functions(GetAllActorsOfClass, SpawnActorFromClass) must be called in game thread
