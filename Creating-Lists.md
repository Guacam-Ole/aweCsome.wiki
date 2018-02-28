# Introduction
To create a table you have to create any entity (class) and simply tell AweCsome to create a list from it. AweCsome detects the correct SharePoint FieldType by the Propertytypes within that entity. If this detection isn't the way you want to, you can hint AweCsome about the Properties.

# Create a simple list
Simply call AweCsomeTable.CreateTable() with the Type of your entity. 

_Example_

You have an entity called `Car`:
```C#
public class Car {`
  public enum Colors {Green, Blue, Yellow, Other}
  public string Manufacturer {get;set;}
  public int Seats {get;set;}
  public Colors Color {get;set;}
}
```
Now you simply create a List from your entity by calling:
```C#
new AweCsomeTable{ClientContext=clientContext}.CreateTable(typeof(Car));
```

You will see a newly created CustomList with the Name "`Car`" with the following fields:

 | Field          | Type                                   |
 | -------------- | ---------------------------------------|
 | Manufacturer   | Text                                   |
 | Seats          | Number                                 |
 | Color          | Choice (Green,Blue,Yellow,Other)       |

Yes. [Simple as that](https://www.youtube.com/watch?v=0p_1QSUsbsM) :) 

# Creation-Attributes
You can fine-tune the appearance of lists and fields by [List-Attributes](List-Attributes) and [Field-Attributes](Field-Attributes)

# LookUps
Working with LookUps can be done in different ways (with or without attributes). See the [Lookup-Fields](Lookup-Fields) Documents to get the details


# Multiple-Selection
Whether a field may contain multiple Values is never defined by attributes but always by the property. If the type is an array type, the field allows multiple-Values. If it is not, it isn't

_Example:_
```C#
[LookupId]
public int ManufacturerId {get;set;}
```
creates s single lookup-field.

```C#
[LookupId]
public int[] ManufacturerId {get;set;}
```
creates a multi lookup-field

# Default conversions
If no Attribute is given, AweCsome automatically converts using the following rules:

| C# - Type     | SharePoint-FieldType |
|---------------|----------------------|
| byte          | Number               |
| int           | Number               |
| decimal       | Number               |
| double        | Number               |
| single        | Number               |
| bool          | Boolean              |
| string        | Text                 |
| DateTime      | DateTime             |
| others        | Invalid (error)      |

**Note:** While int includes all signed and unsigned int values (16,32 and 64 bits) you have to make sure to set Min and/or Max-values if the C#-Type has a smaller range than the SharePoint-Type to avoid errors. (e.g. set `Min` to 0 in unsigned integers) using the `Number`-Attribute