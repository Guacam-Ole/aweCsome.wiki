# List structure functions
The following describes the functions for creating and modifying list structures.

## Create Table
`Guid CreateTable<T>`

Example:
```C#
var newTableId=_aweCsomeTable.CreateTable<Car>();

## Get Choices from field
`string[] GetAvailableChoicesFromField<T>(string propertyname)`

Example:
```C#
Console.WriteLine("Select one of the following colors:");
foreach (string colorName in _aweCsomeTable.GetAvailableChoicseFromField<Car>("Color")) {
  Console.WriteLine(colorName);
}
```

## Check if a table exists
`bool Exists<T>();`

Example:
```C#
if (!_aweCsomeTable.Exists<Car>()) 
   throw new Exception("No Car-List found");
```

## Update structure
This compares the current entity with the fields stored in SharePoint and stores the changes into the SharePoint List
`void UpdateTableStructure<T>();`

Example:
```C#
_aweCsomeTable.UpdateTableStructure<Car>();
```


