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

# Optional List-Attributes
AweCsome uses the classname of your entity to detect the listname to be used on creation. It also creates a `CustomList` by default. You can change this behavior (and other properties) by using attributes:
```C#
[InternalName("Vehicle")]
public class Car {
...
}
```

The following Attributes are being recognized:
## InternalName
`[InternalName(string listname)]`changes the list name

_Example_: `[InternalName("Vehicle")]`

## Description
`[Description(string description)]` changes the description

_Example_: `[Description("Everything that moves")]`

## ListTemplateType
`[ListTemplateType(int templateTypeId)` changes the templateType 

`[ListTemplateType(ListTemplateType templateType)` changes the templateType 

_Examples_: `[ListTemplateType("102")]`,`[ListTemplateType(ListTemplateType.Survey)]`

## DocumentTemplateType
`[DocumentTemplateType(DocumentTemplateType templateType)` changes the documenttemplateType 

_Example_: `[DocumentTemplateType("OneNote")]`

## QuickLaunch
`[QuickLaunch(bool showinQuickLaunch)` changes the quicklaunch-visibility

`[QuickLaunch(QuickLaunchOptions quickLaunchOption)` changes the quicklaunch-visibility

_Examples_: `[QuickLaunch(true)]`,`[QuickLaunch(QuickLaunchOptions.On)]`

## TemplateFeatureId
`[TemplateFeatureId(Guid featureId)` changes the FeatureId

_Example_: `[TemplateFeatureId(Guid.NewId(myFeatureIdString))]`

## Url
`[Url(string url)]` changes the Url

_Example_: `[Url("mysite\vehicle")]`

# Optional Field-Attributes
Not only the lists can have multiple Attributes to change their behaviour, the Fields can have them, too. 
The usage is still the same:
```C#
public class Car {
  [DisplayName("Passenger Seats")]
  public int Seats {get;set;}  
...
}
```
The following _optional_ Attributes are recognized:
## InternalName
`[InternalName(string internalName)]`changes the internal name

_Example_: `[InternalName("PassengerSeats")]`

## DisplayName
`[DisplayName(string displayName)]`changes the displayname

_Example_: `[DisplayName("Passenger Seats")]`

## Description
`[Description(string description)]` changes the description

_Example_: `[Description("How many passengers fit into this vehicle")]`

## AddToDefaultView
`[AddToDefaultView]` if set, this field is added to the default view. No Parameters

## Type-Fields
Type-Fields define which fieldtype to create. If none of this is present, the fieldtype will be chosen by the property type. (e.g. string=Text, enum=Choice)

### Boolean
`[Boolean(DefaultValue=false)]` Defines this as a boolean field. DefaultValue can define the default behavior.

### Choice
`[Choice]` Defines this as a choice field. Can have additional properties:
`[Choice(Choices=new string[] {"one", "two", "three"})]` Defines the available choices. Not required on Enum-Fields

`[Choice(DisplayChoices=DisplayChoiceTypes.DropDown)]` Defines the visual appearance. Allowed values are `DropDown`, `RadioButtons`and `CheckBoxes` (for Multi-Choice-Fields)

`[Choice(AllowFillIn=true)]` Sets the "Allow Fill-In"-property

`[Choice(DefaultValue="one")]` Sets the default value

### Currency
`[Currency]` defines this as a currency field. Can have additional properties:

`[Currency(Min=0)]` Sets the minimum value

`[Currency(Max=100)]` Sets the maximum value

`[Currency(NumberOfDecimalPlaces=0)]` Sets the number of decimal places

`[Currency(CurrencyLocaleId=34)]` Sets the currencyLocaleId

### DateTime
`[DateTime]` defines a date field. Can have additional properties:

`[DateTime(DateTimeFormat=DateTimeFormat.DateOnly)]` Sets the DateTime-Format. Can be `DateTime` or `DateOnly`

`[DateTime(DefaultValue="2013-03-03")] Sets the default value

`[DateTime(DateTimeFriendlyFormatType=DateTimeFriendlyFormatType.Relative)] Sets the friendly (human-readable) time-format





