# User functions
Not really an entity-framework - feature but helpful/required on communication with SharePoint, the following helpers exist in the AweCsome-Framework

## Get current user
`AweCsomeUser GetCurrentUser()`

This retrieves the current SharePoint user.

Example:
```C#
var userName=_aweCsomePeople.GetCurrentUser().Title:
```

## Check if user is in a specific usergroup
`bool UserIsInGroup(string groupname, int? userId=null);`
if no userId is given, the current User is checked

Example:
```C#
if (!_aweCsomePeople.UserIsInGroup("VIP")) throw new Exception("You must be a VIP to see this content");
```

## Search for a user
`List<AweCsomeUser> Search(string query, string uniqueField, int maxSuggestions = 100, PrincipalSource principalSource = PrincipalSource.All, PrincipalType principalType = PrincipalType.User, int sharePointGroupId = -1);`

- `query` may contain a part of the username
- `uniqueField` defines the unique user-field used for "EnsureUser" and depends on your AD-Settings.
- `maxSuggestions` can limit the amount of results
- `PrincipalSource` can contain one of the following:
   ```C#
   public enum PrincipalSource
   {
        None = 0,
        UserInfoList = 1,
        Windows = 2,
        MembershipProvider = 4,
        RoleProvider = 8,
        All = 15
   }
   ```
- `PrincipalType` can contain one of the following: 
   ```C#
   public enum PrincipalType
   {
        None = 0,
        User = 1,
        DistributionList = 2,
        SecurityGroup = 4,
        SharePointGroup = 8,
        All = 15
   }
   ```

Example:
```C#
var janets=_aweCsomePeople.Search("Janet","Description");
```

## Get users inside group
`List<AweCsomeUser> GetUsersFromSiteGroup(string groupname);`

Example:
```C#
var vips=_aweCsomePeople.GetUsersFromSiteGroup("VIP");
```

## Get all sitegroups
`AweCsomeGroup GetGroupFromSite(string groupname);`

```C#
var vipGroup=_aweCsomePeople.GetGroupFromSite("VIP");
```


