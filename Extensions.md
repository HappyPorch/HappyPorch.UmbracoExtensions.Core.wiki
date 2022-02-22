The package contains a number of extension methods that can be used within your Umbraco project.
This page details the available methods and some examples of how and when to use them.

Namespace: `HappyPorch.UmbracoExtensions.Core.Extensions`

# Collection Extensions
A number of extension methods that can be used on a collection of (usually) `IPublishedContent` objects.

## Visible
**Description:** Gets all visible elements in the collection (checks if a `umbracoNaviHide` property on each node is not `true`).

**Examples:**

Get list of child nodes that are not marked as hidden:
```c#
var childrenToDisplay = Model.Children.Visible();
```

## ChunkBy
**Description:** Splits a collection into collections of the same size.\
So when passing `2` a collection of 6 nodes will be be split into 3 groups of 2, and when passing `3` a collection of 6 nodes will be split into 2 groups of 3.

**Examples:**

Render child nodes in columns of two items each:
```razor
@{
  var groups = Model.Children.ChunkBy(2);

  foreach (var group in groups)
  {
    <div class="column">
      @foreach (var node in group)
      {
        <div>@node.Name</div>
      }
    </div>
  }
}
```

## SplitInto
**Description:** Splits a collection into x parts.\
So when passing `2` a collection of 6 nodes will be be split into 2 groups of 3, and when passing `3` a collection of 6 nodes will be split into 3 groups of 2.

**Examples:**

Render child nodes in two separate columns:
```razor
@{
  var groups = Model.Children.SplitInto(2);

  foreach (var group in groups)
  {
    <div class="column">
      @foreach (var node in group)
      {
        <div>@node.Name</div>
      }
    </div>
  }
}
```

# Configuration Extensions
A number of extension methods that is used to retrieve configuration settings (i.e. `WebsiteSettings` node) for a site.

## GetAuxiliaryContent
**Description:** Gets the strongly typed auxiliary content (e.g. website settings or website components) for the current site.\
It uses generic types to pass in the composition interface of the auxiliary folders properties, and the type of the document type to return.\
The `Func` parameter passed in should return the property where the auxiliary folder is selected (using an MNTP).

**Examples:**

Get the website settings node for the current site and use some settings:
```c#
var websiteSettings = Model.GetAuxiliaryContent<IAuxiliaryFolders, WebsiteSettings>(s => s.WebsiteSettings);

foreach (var item in websiteSettings.HeaderNavigation)
{
 ...
}
```

**Note:** There is also a second `GetAuxiliaryContent` method without the generic parameters, but that is only there for legacy reasons and shouldn't be used.

## GetAssignedContentItem
**Description:** Gets the page being browsed by the user.

**Examples:**

Get the current page node:
```c#
var currentPage = ConfigurationExtensions.GetAssignedContentItem();
```

**Note:** This method is not really used anymore and it's generally better to use the built-in property from Umbraco: `Umbraco.AssignedContentItem`.

# Date Extensions
Contains extensions to format `DateTime` objects.

## ToSuffixString
**Description:** Datetime formatter that also handles suffixes (th, st, nd and rd). Use 'nn' or 'NN' for the suffix token.

**Examples:**

Display a date with the suffix added to the day:
```c#
@Model.DisplayDate.ToSuffixString("ddNN MMMM yyyy") // will display as "22nd February 2022"
```

# HtmlString Extensions
Extension methods to modify an `HtmlString` instance.

## RemoveSurroundingTag
**Description:** Removes the first surrounding tag of the HTML string.

**Examples:**

Remove the `p` tag that surrounds most Rich Text Editor values in Umbraco:
```razor
<div>
  @Model.Text.RemoveSurroundingTag("p") // will render "<p>Lorem ipsum dolor sit amet</p>" just as "Lorem impsum dolor sit amet"
</div>
```

# Language Extensions

# Media Extensions

# Partial View Extensions

# String Extensions

# UmbracoHelper Extensions

# Url Extensions

# ViewDataDictionary Extensions