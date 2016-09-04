# Attention: we're still testing!

# MemoryUtils
MemoryUtils consists of a set of methods to perform a variety of recurrent operations to deal with files in an Android device. It can be used to easily copy, save, delete files and objects forgetting about having to deal with those _Input/OutputStreams_ issues that crowd your code with `try/catch` blocks, making it unreadable.

All you have to care about is indicating the path to the files and calling the corresponding method. They will return a _Result_ object containing a boolean to tell you whether the operation was successful or not, and the objects requested. Here's a quick example about how to save an object:

    CustomObject myCustomObject;

    Path path = new Path.Builder(context)
        .storageDirectory(Path.STORAGE_PUBLIC_EXTERNAL)
        .folder("mySavedObjects")
        .file("myCustomObject")
        .build();

    Result<File> result = MemoryUtils.saveObject(path, myCustomObject);
    if (result.isSuccessful){
       // Object has been saved to folder mySavedObjects in external public directory
    }

## What can I do with this library? 
Currently this library has methods to perform the following operations:
- Copying from an _InputStream_
- Importing a file, a database or a bitmap from assets
- Saving/loading a text file, an object, a `byte[]` or the _SharedPreferences_
- Duplicating, deleting a file
- Creating, emptying a folder
- Checking if a file exists, is a folder or is empty
- Getting the longest valid path from a path
- Getting a list of files in a directory
- Printing a folder's file tree
- Checking if external memory is available

See _Functions_ below.

## How do I use the library?
Just call `MemoryUtils.whicheverMethod()` and get the _Result_ object:

    Result<File> result = MemoryUtils.saveSharedPreferences(myPath, mySharedPreferneces);

And that's basically it.

To specify paths to files, you can use a _String_ or a _Path_ object. What's the difference?
- Creating a _Path_ object is easier than having to remember the correct method to generate the _String_ path.
- When calling creation methods, such as saving, importing or duplicating a file, middle folders will be created automatically.
- You'll get much more precise log information and, what's best, human-readable!

## How to use the _Path_ class
An ordinary path consists of three parts: **storage directory**, **middle folders** and **file**. For example, in path _file:///data/data/my.aplication.package/files/myOwnFolder/myOwnFolderB/myFile.txt_:

- _file:///data/data/my.aplication.package/files_ is the **storage directory**.
- _/myFolder/myFolderB_ are the **middle folders**.
- _/myFile.txt_ is the **file**.

To create a _Path_ you must use _Path.Builder_ class and specify the storage directory (external memory [SD card] or internal memory [phone]), the middle folders (folders between the storage directory and the file) and the file. To do so, use _Path.Builder_'s homonymous methods:

    Path myPath = new Path.Builder(context)
        .storageDirectory(Path.STORAGE_PUBLIC_INTERNAL)
        .folder("myFolder")
        .file("myFile.txt")
        .build();

The path created would be _data/data/your.application.package.name/files/myFolder/myFile.txt_. Now you can use `myPath` to call a method from MemoryUtils. If you need an explanation of the methods we've just called:

- Method **builder.storageDirectory()** receives a constant to specify one of the different base storage directories in an Android device. These are `STORAGE_PUBLIC_EXTERNAL`, `STORAGE_PRIVATE_INTERNAL` and `STORAGE_PRIVATE_EXTERNAL`. This is the minimum method required that you need to call to build a _Path_. Check every storage directory in _What's this library made of?_ below.
- Method **builder.folder()** can be called if you want to specify any folders within the storage directory. This method can be called several times to specify a longer path. Folders will be added to the path in the same order they were added to the _Builder_. If you don't want the path to include any middle folder, don't call this method.
- Method **builder.file()** adds the name of the file that you want to reference. If you want to reference a folder and not a file, just don't call this method.
- Method **builder.build()** will return the _Path_ object defined. The _Path_ will be null if you don't call at least `storageDirectory()` (or `databaseDirectory()`) to indicate a storage directory. An _InvalidPathException_ will be thrown if you try to use a null _Path_ when calling a method.

But for folders, it doesn't matter the order in which you call _Builder_'s methods; the _Path_ will be structured the same way: storage directory + folders + file. Just remember to call `build()` at the end and to add folders in the right order.

    Path correctPath = new Path.Builder(context)
        .file("myFile.txt")
        .folder("MyFolder")
        .folder("MySecondFolder")
        .storageDirectory(Path.STORAGE_PUBLIC_EXTERNAL)
        .folder("MyThirdFOlder")
        .build();

This will create a _Path_ referencing _storage/sdcard/MyFolder/MySecondFolder/MyThirdFolder/myFile.txt_. However:

    Path incorrectPath = new Path.Builder(context)
        .folder("MyThirdFolder")
        .file("myFile.txt")
        .storageDirectory(Path.STORAGE_PUBLIC_EXTERNAL)
        .folder("MyFolder")
        .folder("MySecondFolder")
        .build();

This will create a _Path_ referencing _storage/sdcard/MyThirdFolder/MyFolder/MySecondFolder/myFile.txt_.

## Functions
Now you know how to create _Path_ objects, you can use them in method calls. Every method in MemoryUtils using a path can be called passing the path as a _String_ or as a _Path_ object. Using a _Path_ object, middle folders will be automatically created for you, whereas using a _String_, you are the sole responsible for assuring that middle folders exist. Besides, it is far much easier to create a path using _Path_ than trying to remember the correct method to get the right path.

### Saving
You can save an object, a text, a `byte[]` or the values in a _SharedPreferences_ object using a `save*()` method. Let's save an instance of _CustomObject_ using the path created before:

    CustomObject myCustomObject;
    Result<File> result = MemoryUtils.saveObject(myPath, myCustomObject);
    if (result.isSuccessful){
       // Object has been saved
    }

This snippet saves `myCustomObject` to _storage/sdcard/mySavedObjects/myCustomObject_. It will check whether folder `mySavedObjects` exists and create it for you if it doesn't. The `result.getResult()` will return a _File_ object pointing to the file stored in the device. You actually don't need to keep it in order to retrieve it, since methods to do so use a _Path_ and you already have the _Path_ object that points to the file.

(To save a _File_, given that the _File_ already exists somewhere, use `MemoryUtils.duplicateFile()` method.)

### Loading
You can retrieve any file previously saved or already existing in an Android device's memory by calling any of the `load*()` methods. Let's retrieve the file we've just saved:

    Result<CustomObject> result = MemoryUtil.loadObject(myPath, CustomObject.class);
    if (result.isSuccessful()){
        CustomObject myCustomObject = result.getResult();
    }

### Importing
You can import files from the assets folder. This way you can import an image in the form of a _Bitmap_; another file in the form of a _File_; or even a database file.

#### Import a file from assets
Let's import a simple mp3 file from assets to our SD card:

    Path mp3Path = new Path.Builder(context)
        .storageDirectory(Path.STORAGE_PUBLIC_EXTERNAL, Path.TYPE_MUSIC)
        .file("mySong.mp3")
        .build();

    Result<File> result = MemoryUtils.imporFromAssets(context, "mySong.mp3", mp3Path);
    if (result.isSuccessful()){
        File mp3File = result.getResult();
    }

#### Import database from assets
We can import a database from assets and set it as the application's database just as easy as calling a method:

    Result<File> result = MemoryUtils.importDatabaseFromAssets(context, "myDatabaseName.sqlite");
    if (result.isSuccessful()){
        // Database has been imported.
    }

#### Other operations
MemoryUtils library has also methods to perform basic operations with files, such as duplicating, deleting, checking if a file exists, if it's a folder, if it's empty, clearing a folder… Most of these methods return a simple boolean instead of a _Result_. The difference between using these methods instead of calling the original ones is:

1. They log precise and human-readable information.
2. They make verifications to ensure that the method is being invoked properly. 

For example, if you used `File.mkdir()` on a _File_ whose path is wrong (because it doesn't exist), the ordinary method would only return `false` but you would never know the reason, just that it couldn't be created. Using `MemoryUtils.createFolder()` would return an _InvalidParameterException_ with the reason why it failed, so the issue wouldn't go unaware. It would also log this information or any other information pointing to the cause, which otherwise you'd have to try collecting on your own.

## What's this library made of?
If you need to know more, every public method in this library has its own javadoc. About the main classes you'll be using, here is what they are in short:

- **MemoryUtils:** is just a set of static methods to perform operations with files. You can read the full list above. Almost every operation needs one or two _Path_ objects, depending on the method, and return a _Result_ object. Others return simple booleans.
- **Path:** an object representation of a path. To create one you must call `builder.storageDirectory()` passing one of the following storage constants depending on the place in memory that you want to use:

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

    - **Path.Builder:** a class that will create the _Path_ object that you need. It lets you specify the storage directory (internal/external private/public memory), the middle folders and the file name. It will call Android methods necessary to get the paths for you, so you don't have to remember them. These are the following:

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

- **Result<T>:** most of methods in MemoryUtils returns a _Result_ object. It's mereley an information container. It consists of a boolean that indicates if the operation was successful, the object resulting from the operation and the reason of the failure in case the operation was not successful. For example, if you want to retrieve an object from a file, calling `result.isSuccessful()` will tell you if the operation was successful; calling `result.getResult()` will get you the object retrieved; and calling `result.getMessage()` will get you the error message in case the method resulted in failure. 

## Logging Information and Exceptions
Information about method results is logged by default. You can disable the logging function by calling `MemoryUtils.setLoggingEnabled(false)`. Error messages are not user-friendly since they contain paths and should not be shown to the end user.

Also, MemoryUtils throws _InvalidParameterExceptions_ and _NotADirectoryExceptions_ when you're calling its methods improperly. You can prevent these exceptions from being thrown by calling `MemoryUtils.setThrowingExceptions(false)`. However, these exceptions would never be thrown if you implement methods correctly, so I discourage you from disabling it.