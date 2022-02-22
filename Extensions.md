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

# Date Extensions

# HtmlString Extensions

# Language Extensions

# Media Extensions

# Partial View Extensions

# String Extensions

# UmbracoHelper Extensions

# Url Extensions

# ViewDataDictionary Extensions