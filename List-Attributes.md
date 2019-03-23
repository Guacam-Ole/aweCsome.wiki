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
`[DocumentTemplateType(int templateType)` changes the documenttemplateType 

_Example_: `[DocumentTemplateType(4)]` //OneNote

## QuickLaunchOption
`[QuickLaunchOption(bool displayOnQuickLaunch)` changes the quicklaunch-visibility

`[QuickLaunchOption(QuickLaunchOptions quickLaunchOption)` changes the quicklaunch-visibility

_Examples_: `[QuickLaunchOption(true)]`,`[QuickLaunchOption(QuickLaunchOptions.On)]`

## TemplateFeatureId
`[TemplateFeatureId(Guid featureId)` changes the FeatureId

_Example_: `[TemplateFeatureId(Guid.NewId(myFeatureIdString))]`

## Rating
`[RatingAttribute(VotingExperience votingExperience)]` sets the rating behaviour
`[RatingAttribute(int votingExperience)]` sets the rating behaviour

_Example_: `[Rating(VotingExperience.Likes)]`

## Versioning
`[VersioningAttribute(bool enableVersioning=true, bool enableMinorVersioning=false)]` sets the versioning behaviour

_Example_: `[Versioning]` // Enables Versioning