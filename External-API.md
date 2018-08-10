The following calls are added to the API class, that will not change in the future:

the API is here: [API.cs](https://github.com/GER-Space/Kerbal-Konstructs/blob/master/src/ExternalAPI/API.cs)

### public static string SpawnObject(string modelName)
Spawns a static object with the disiret model-name and starts the editor. The static is stored in the savegame. 
Returns the unique identifier of the static

### public static void RemoveStatic(string uuid)