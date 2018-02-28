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
