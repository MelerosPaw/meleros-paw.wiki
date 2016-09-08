Just call `MemoryUtils.whicheverMethod()` and get the _Result_ object:

    Result<File> result = MemoryUtils.saveSharedPreferences(myPath, mySharedPreferneces);

And that's basically it.

To specify paths to files, you can use a _String_ or a _Path_ object. What's the difference?
- Creating a _Path_ object is easier than having to remember the correct method to generate the _String_ path.
- When calling creation methods, such as saving, importing or duplicating a file, middle folders will be created automatically.
- You'll get much more precise log information and, what's best, human-readable!

See [How to use the Path class](https://github.com/Triodesabios/meleros-paw/wiki/How-to-use-the-Path-class).