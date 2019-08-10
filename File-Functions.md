# File functions
The following describes file functions inside Documentlibraries as well as attachments on single items

## List Attachment names
`List<string> SelectFileNamesFromItem<T>(int id);`

Example:
```C#
var filenamesOnFirstCar=_aweCsomeTable.SelectFileNamesFromItem<Car>(1);
```

## Retrieve Attachments
`Dictionary<string, Stream> SelectFilesFromItem<T>(int id, string filename = null);`

Example:
```C#
var techSheet=_aweCsomeTable.SelectFilesFromItem<Car>(id,"techsheet.pdf").First();
Console.WriteLine($"retrieving file '{techSheet.Key}');
browserhelper.Download(techSheet.Value);
```

## Add Attachment
`void AttachFileToItem<T>(int id, string filename, Stream filestream);`

Example:
```C#
System.IO.FileStream fileStream=GetStream();
_aweCsomeTable.AttachFileToItem<Car>(1,"upload.zip",fileStream);
```

## Delete Attachment
`void DeleteFileFromItem<T>(int id, string filename);`

Example:
```C#
_aweCsomeTable.DeleteFileFromItem<Car>(1,"upload.zip");
```

## Add File to Document Library
`string AttachFileToLibrary<T>(string folder, string filename, Stream filestream, T entity); `

Returns the path of the file

```C#
System.IO.FileStream fileStream=GetStream();
_aweCsomeTable.AttachFileToLibrary<CarDocument>("technical","howtoopenroof.pdf", fileStream, new CarDocument { Source="Manufacturer", Confident=false});
```

## Retrieve files from a Document Library
`List<AweCsomeLibraryFile> SelectFilesFromLibrary<T>(string foldername, bool retrieveContent = true) `

Example:
```C#
var manufacturerFiles=_aweCsomeTable.SelectFilesFromLibrary<CarDocument>("technical").Where(q=>q.Source=="Manufacturer");
```

## Retrieve single file from Document Library
`AweCsomeLibraryFile SelectFileFromLibrary<T>(string foldername, string filename)`

Example:
```C#
var roofDocument=_aweCsomeTable.SelectFileFromLibrary<CarDocument>("technical","howtoopenroof.pdf");
```

## Add folder to Document Library
`string AddFolderToLibrary<T>(string folder);`

Example:
```C#
_aweCsomeTable.AddFolderToLibrary<CarDocument>("technical");
_aweCsomeTable.AddFolderToLibrary<CarDocument>("technical/EN");
_aweCsomeTable.AddFolderToLibrary<CarDocument>("technical/DE");
```

## Delete files from Document Library
`void DeleteFilesFromDocumentLibrary<T>(string path, List<string> filenames);`

Example:
```C#
_aweCsomeTable.DeleteFilesFromDocumentLibrary<CarDocument>("technical", new List<string> { "howtoopenroof.pdf", "horn.pdf"});
```

## Delete all files from folder in Document Library
`void DeleteFolderFromDocumentLibrary<T>(string path, string folder);`

Example:
```C#
_aweCsomeTable.DeleteFolderFromDocumentLibrary<CarDocument>("technical","DE");
```



