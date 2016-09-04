Every public method in this library has its own javadoc. About the main classes you'll be using, here is what they are in short:

## MemoryUtil
It is just a set of static methods to perform operations with files. You can read the full list above. Almost every operation needs one or two _Path_ objects, depending on the method, and return a _Result_ object. Others return simple booleans.

## Path
An object representation of a path. To create one you must call `builder.storageDirectory()` passing one of the following storage constants depending on the place in memory that you want to use:

- `STORAGE_PRIVATE_INTERNAL`
- `STORAGE_PRIVATE_EXTERNAL`
- `STORAGE_PUBLIC_EXTERNAL`
- `STORAGE_PREDEFINED_PUBLIC_EXTERNAL`
- `STORAGE_PREDEFINED_PRIVATE_EXTERNAL`

    When using `STORAGE_PREDEFINED_PUBLIC_EXTERNAL` or `STORAGE_PREDEFINED_PRIVATE_EXTERNAL` you'll be using Android predefined folders. They're intended to keep the things that you want to save ordered according to Android. To tell MemoryUtils the name of the predefined directory you have to pass to method `build.storageDirectory()` any of the following type constants too:

- `TYPE_ALARMS`
- `TYPE_DCIM`
- `TYPE_DOCUMENTS`
- `TYPE_DOWNLOADS`
- `TYPE_MOVIES`
- `TYPE_MUSIC`
- `TYPE_NOTIFICATIONS`
- `TYPE_PICTURES`
- `TYPE_PODCASTS`
- `TYPE_RINGTONES`

For example:

    Path path = new Path.Builder(context)
        .storageDirectory(Path.STORAGE_PREDEFINED_PRIVATE_EXTERNAL, Path.TYPE_MUSIC)
    […]

### Path.Builder
This is the class that will create the _Path_ object that you need. It lets you specify the storage directory (internal/external private/public memory), the middle folders and the file name. It will call Android methods necessary to get the paths for you, so you don't have to remember them. These are the following:

    - For  **private internal** directory:  
    `context.getFilesDir());`

    - For **private external** directory:  
    `context.getExternalFilesDir(null).getPath();`

    - For **public external** directory:  
    `Environment.getExternalStoragePublicDirectory(Environment.SOME_CONSTANT).getPath();`

    - For **predefined public external** directory:  
    `Environment.getExternalStoragePublicDirectory(Environment.SOME_CONSTANT).getPath();`

    - For **predefined private external** directory:  
    `context.getExternalFilesDir(Environment.SOME_CONSTANT).getPath();`

    - For **assets** directory:  
    `context.getAssets().open(fileName);`

    - For **database** directory:  
    `context.getDatabasePath(databaseName).getPath();`

## Result<T>
Most of methods in MemoryUtils returns a _Result_ object. It's mereley an information container. It consists of a boolean that indicates if the operation was successful, the object resulting from the operation and the reason of the failure in case the operation was not successful. For example, if you want to retrieve an object from a file, calling `result.isSuccessful()` will tell you if the operation was successful; calling `result.getResult()` will get you the object retrieved; and calling `result.getMessage()` will get you the error message in case the method resulted in failure.