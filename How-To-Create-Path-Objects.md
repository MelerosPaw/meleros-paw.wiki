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

- Method **builder.storageDirectory()** receives a constant to specify one of the different base storage directories in an Android device. These are `STORAGE_PUBLIC_EXTERNAL`, `STORAGE_PRIVATE_INTERNAL` and `STORAGE_PRIVATE_EXTERNAL`. This is the minimum method required that you need to call to build a _Path_. Check every storage directory in [What's this library made of?](https://github.com/Triodesabios/meleros-paw/wiki/What's-this-library-made-of%3F) section.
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