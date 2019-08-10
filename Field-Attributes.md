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
# Ignore Attributes
Some fields might be readonly or you also could decide to not store the values into SharePoint at all. For that purpouse you can Ignore-Attributes.

## IgnoreOnCreation
`[IgnoreOnCreation]` if set this field will NOT be created in SharePoint

## IgnoreOnInsert
`[IgnoreOnInsert]` if set, the field value will NOT be saved

## IgnoreOnUpdate
`[IgnoreOnUpdate]` if set, updates will NOT be saved

## IgnoreOnSelect
`[IgnoreOnSelect]` if set, values will NOT be read from SharePoint

## Typical Ignore-Examples
```C#
[IgnoreOnCreation, IgnoreOnUpdate]
public DateTime Created {get;set}
[IgnoreOnCreation, IgnoreOnInsert]
public DateTime Modified {get;set;}
[IgnoreOnCreation, IgnoreOnUpdate, IgnoreOnInsert]
public int Id {get;set;}
```
# Basic Attributes
The following Attributes change the general behavior:

## AddToDefaultView
`[AddToDefaultView]` if set, this field is added to the default view. No Parameters

## ChangeTypeOnCreation
`[ChangeTypeOnCreation]` For ***Internal*** fields (marked by `[IgnoreOnCreation]` AweCsome by default does nothing. But if you want to use an internal field that behaves other than the standard you can use this attribute.

For Example if you create a task-List, the `Assigned-To`-Field is already there being a single `PersonField`. If you want to change that to to a `MultiPersonField` you can do this by assigning the correct Attributes and add the `ChangeTypeOnCreation` - Attribute. This will change the behavior of that field on creation.

## DisplayName
`[DisplayName(string displayName)]`changes the displayname

_Example_: `[DisplayName("Passenger Seats")]`

## Index
`[Index]` sets this field to be indexed


## Required
`[Required]` sets this field to be required

`[Required(false)]` sets this field to be NOT required

## Unique
`[Unique]` enforces Unique-Values


# Fieldtype-Attributes
Fieldtype-Attributes define which fieldtype to create. If none of this is present, the fieldtype will be chosen by the property type. (e.g. string=Text, enum=Choice, int=number)

## Boolean
`[Boolean(DefaultValue=false)]` Defines this as a boolean field. DefaultValue can define the default behavior.

## Choice
`[Choice]` Defines this as a choice field. Can have additional properties:

`[Choice(Choices=new string[] {"one", "two", "three"})]` Defines the available choices. Not required on Enum-Fields

`[Choice(DisplayChoices=DisplayChoiceTypes.DropDown)]` Defines the visual appearance. Allowed values are `DropDown`, `RadioButtons`and `CheckBoxes` (for Multi-Choice-Fields)

`[Choice(AllowFillIn=true)]` Sets the "Allow Fill-In"-property

`[Choice(DefaultValue="one")]` Sets the default value

## Currency
`[Currency]` defines this as a currency field. Can have additional properties:

`[Currency(Min=0)]` Sets the minimum value

`[Currency(Max=100)]` Sets the maximum value

`[Currency(NumberOfDecimalPlaces=0)]` Sets the number of decimal places

`[Currency(CurrencyLocaleId=34)]` Sets the currencyLocaleId

## DateTime
`[DateTime]` defines a date field. Can have additional properties:

`[DateTime(DateTimeFormat=DateTimeFormat.DateOnly)]` Sets the DateTime-Format. Can be `DateTime` or `DateOnly`

`[DateTime(DefaultValue="2013-03-03")] Sets the default value

`[DateTime(DateTimeFriendlyFormatType=DateTimeFriendlyFormatType.Relative)] Sets the friendly (human-readable) time-format

## Lookup, LookupId
See the [Lookup-Document](Lookups) for these Attributes

## ManagedMetadata
`[ManagedMetadata]` defines a managed metadata ("Tag")-Field. Has the following properties:

`[ManagedMetadata(TermSetId=Guid.NewId())]` **required** defines the GUID of the TermSet to be used

`[ManagedMetadata(TermSetName="MagicalTermset"]` **required** defines the name of the TermSet to be used

`[ManagedMetadata(AllowFillIn=true]` sets the "Allow Fill-In"-Property


## Note
`[Note]` defines a note (multiline-text)-field. Has the following optional properties:

`[Note(NumberOfLinesForEditing=6]` Sets the number of lines to be displayed

`[Note(AppendChangesToExistingText=true)]` Defines that new Content as appended to already existing values

`[Note(AllowRichText=true)]` Set that richtext may be used

## Number
`[Number]` defines a number - field. Has the following optional properties:

`[Number(Min=0)]` sets the minimum-value

`[Number(Max=100)]` sets the maximum-value

`[Number(NumberOfDecimalPlaces=0)]` sets the number of decimal places

`[Number(DefaultValue=42)]` sets the default value

`[Number(ShowAsPercentage=true)]` show as percentage

## Text
`[Text]` defines a single-line text-field. Can have the following properties:

`[Text(MaxChars=255)]` sets the maximum number of characters

`[Text(DefaultValue="dbddhkp")]` sets the default value

## Url
`[Url]` defines an url field. Can have the following property:

`[Url(UrlFieldFormatType=UrlFieldFormatType.Hyperling)]` sets the formattype. Can be `Hyperlink` or `Image`

## User
`[User]` defines a person field. Can have the following properties:

`[User(FieldUserSelectionMode=FieldUserSelectionMode.PeopleOnly)]` sets the SelectionMode. Can be `PeopleOnly` or `PeopleAndGroups`

`[User(UserSelectionScope=34)]` sets the UserSelectionScope











