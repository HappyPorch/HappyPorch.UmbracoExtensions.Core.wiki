This contains any custom Property Editors used in the site.

Namespace: `HappyPorch.UmbracoExtensions.Core.PropertyEditors`

# NestedContentElementsPropertyEditor
This is a the property editor used for the `Nested Content - Elements` data types. It inherits the base `NestedContentPropertyEditor` and the functionality is exactly the same (we just use the different property editor alias elsewhere to handle the behaviour of any properties using this data type).

The main difference on the fronted is that for any properties using this data type/property editor the "Add Modules" button will be hidden for non-admin CMS users. This is intended to allow page structures using content modules to be set up by admins, but not changed by editors (they can only edit the content for existing modules list in the property).