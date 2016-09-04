Now you know how to create _Path_ objects, you can use them in method calls. Every method in MemoryUtils using a path can be called passing the path as a _String_ or as a _Path_ object. Using a _Path_ object, middle folders will be automatically created for you, whereas using a _String_, you are the sole responsible for assuring that middle folders exist. Besides, it is far much easier to create a path using _Path_ than trying to remember the correct method to get the right path.

## Saving
You can save an object, a text, a `byte[]` or the values in a _SharedPreferences_ object using a `save*()` method. Let's save an instance of _CustomObject_ using the path created before:

    CustomObject myCustomObject;
    Result<File> result = MemoryUtils.saveObject(myPath, myCustomObject);
    if (result.isSuccessful){
       // Object has been saved
    }

This snippet saves `myCustomObject` to _storage/sdcard/mySavedObjects/myCustomObject_. It will check whether folder `mySavedObjects` exists and create it for you if it doesn't. The `result.getResult()` will return a _File_ object pointing to the file stored in the device. You actually don't need to keep it in order to retrieve it, since methods to do so use a _Path_ and you already have the _Path_ object that points to the file.

(To save a _File_, given that the _File_ already exists somewhere, use `MemoryUtils.duplicateFile()` method.)

## Loading
You can retrieve any file previously saved or already existing in an Android device's memory by calling any of the `load*()` methods. Let's retrieve the file we've just saved:

    Result<CustomObject> result = MemoryUtil.loadObject(myPath, CustomObject.class);
    if (result.isSuccessful()){
        CustomObject myCustomObject = result.getResult();
    }

## Importing
You can import files from the assets folder. This way you can import an image in the form of a _Bitmap_; another file in the form of a _File_; or even a database file.

### Import a file from assets
Let's import a simple mp3 file from assets to our SD card:

    Path mp3Path = new Path.Builder(context)
        .storageDirectory(Path.STORAGE_PUBLIC_EXTERNAL, Path.TYPE_MUSIC)
        .file("mySong.mp3")
        .build();

    Result<File> result = MemoryUtils.imporFromAssets(context, "mySong.mp3", mp3Path);
    if (result.isSuccessful()){
        File mp3File = result.getResult();
    }

### Import database from assets
We can import a database from assets and set it as the application's database just as easy as calling a method:

    Result<File> result = MemoryUtils.importDatabaseFromAssets(context, "myDatabaseName.sqlite");
    if (result.isSuccessful()){
        // Database has been imported.
    }

### Other operations
MemoryUtils library has also methods to perform basic operations with files, such as duplicating, deleting, checking if a file exists, if it's a folder, if it's empty, clearing a folder… Most of these methods return a simple boolean instead of a _Result_. The difference between using these methods instead of calling the original ones is:

1. They log precise and human-readable information.
2. They make verifications to ensure that the method is being invoked properly. 

For example, if you used `File.mkdir()` on a _File_ whose path is wrong (because it doesn't exist), the ordinary method would only return `false` but you would never know the reason, just that it couldn't be created. Using `MemoryUtils.createFolder()` would return an _InvalidParameterException_ with the reason why it failed, so the issue wouldn't go unaware. It would also log this information or any other information pointing to the cause, which otherwise you'd have to try collecting on your own.