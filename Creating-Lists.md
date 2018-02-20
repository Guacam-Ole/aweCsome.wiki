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
### InternalName
`[InternalName(string listname)]`changes the list name

Example: `[InternalName("Vehicle")]`

### Description
`[Description(string description)]` changes the description

Example: `[Description("Everything that moves")]`

### ListTemplateType
`[ListTemplateType(int templateTypeId)` changes the templateType 

Example: `[ListTemplateType("102")]`

`[ListTemplateType(ListTemplateType templateType)` changes the templateType 

Example: `[ListTemplateType(ListTemplateType.Survey)]`

### DocumentTemplateType
`[DocumentTemplateType(DocumentTemplateType templateType)` changes the documenttemplateType 

Example: `[DocumentTemplateType("OneNote")]`

### QuickLaunch
`[QuickLaunch(bool showinQuickLaunch)` changes the quicklaunch-visibility

Example: `[QuickLaunch(true)]`

`[QuickLaunch(QuickLaunchOptions quickLaunchOption)` changes the quicklaunch-visibility

Example: `[QuickLaunch(QuickLaunchOptions.On)]`

### TemplateFeatureId
`[TemplateFeatureId(Guid featureId)` changes the FeatureId

Example: `[TemplateFeatureId(Guid.NewId(myFeatureIdString))]`

### Url
`[Url(string url)` changes the Url

Example: `[Url("mysite\vehicle")]`
