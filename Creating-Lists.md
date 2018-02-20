# Introduction
To create a table you have to create any entity (class) and simply tell AweCsome to create a list from it. AweCsome detects the correct SharePoint FieldType by the Propertytypes within that entity. If this detection isn't the way you want to, you can hint AweCsome about the Properties.

## Create a simple list
Simply call AweCsomeTable.CreateTable() with the Type of your entity. 

_Example_

You have an entity called `Car`:
```C#
public class Car() {`
  public enum Colors {Green, Blue, Yellow, Other}
  public string Manufacturer {get;set;}
  public int Seats {get;set;}
  public Colors Color {get;set;}
}
```
Now you simply create a List from your entity by calling:
```C#
new AweCsomeTable().CreateTable(typeof(Car));
```

You will see a newly created CustomList with the Name "`Car`" with the following fields:

 | Field          | Type                                   |
 | -------------- | ---------------------------------------|
 | Manufacturer   | Text                                   |
 | Seats          | Number                                 |
 | Color          | Choice (Green,Blue,Yellow,Other)       |

Yes. [Simple as that](https://www.youtube.com/watch?v=0p_1QSUsbsM) :) 

## List-Attributes
AweCsome uses the classname of your entity to detect the listname to be used on creation. It also creates a `CustomList` by default. You can change this behavior (and other properties) by using attributes:
```C#
[InternalName("Vehicle")]
public class Car {
...
}
```

The following Attributes are Recognized:
  |  Attribute        | Type               | Parameters       | Explanation                                | Example
  | ----------------- | ------------------ | ---------------- | ------------------------------------------ | -----------------------
  | InternalName      | string             | listname         | Changes the internal name of the list      | [InternalName("vehicle")]
  | Description       | string             | description      | Sets the description from the list         | [Description("awesome list")]
  | ListTemplateType  | int                | templateTypeId   | Sets the templateType                      | [ListTemplateType(102)]
  |                   | ListTemplateType   | templateType     | Sets the templateType                      | [ListTemplateType(ListTemplateType.Survey)]



