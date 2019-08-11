# Taxonomy functions

## Retrieve termset id from Taxonomy my name
`void GetTermSetIds(TaxonomyTypes taxonomyType, string termSetName, string groupName, bool createIfNotExisting, out Guid termStoreId, out Guid termSetId);`

where `TaxonomyTypes` can be "SiteCollection" or "Keywords"

## Search vor Taxonomy
`AweCsomeTag Search(TaxonomyTypes taxonomyType, string termSetName, string groupName, string query);`

## Add element to Termset
`Guid AddTerm(TaxonomyTypes taxonomyType, string termSetName, string groupName, Guid? parentId, string name);`

## Rename element
`void RenameTerm(TaxonomyTypes taxonomyType, string termSetName, string groupName, Guid id, string name);`

## Delete element
`void DeleteTerm(TaxonomyTypes taxonomyType, string termSetName, string groupName, Guid id);`