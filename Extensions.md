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
A number of extension methods that handle multi-lingual website scenarios.

## TwoLetterInternetSuffix
**Description:** Overrides two letter ISO language names. Add any missing overrides.

**Examples:**

Get the two letter language code to display in a language dropdown:
```razor
<a href="@Model.Url">@Model.GetCulture().TwoLetterInternetSuffix()</a> // renders out as "en" if culture is English, "de" if German, etc.
```

**Note:** This method is no longer in use as the Umbraco v8 code now can get this out of the box, e.g. `@Model.GetCultureFromDomains()?.Substring(0, 2)`.

## GetLanguageVariants
**Description:** Returns an ordered sequence of translations of the current page.\
When compiling a list of languages, it checks for the cultures of all "home pages" in the root.
There is an overload that takes a specific document type alias of the home page node, otherwise it will use the document type of the rootnode it finds.

**Examples:**

Render a language picker with links to each translated variant of the current page:
```razor
<ul>
  @{
    foreach (var variant in Model.GetLanguageVariants())
    {
      <li><a href="@variant.Url()">@variant.GetCulture().TwoLetterISOLanguageName.ToUpper()</a></li>
    }
  }
</ul>
```

**Note:** This has now been superseeded by the built-in way of getting language variants in v8:
```razor
<ul>
  @foreach (var variant in Model.GetLanguageVariants())
  {
    var variantCulture = variant.GetCultureFromDomains()?.Substring(0, 2);
    if (Culture != variant.GetCultureFromDomains())
    {
      <li><a href="@variant.Url()">@(variantCulture.ToUpper())</a></li>
    }
  }
</ul>
```

## GetHrefLangPages
**Description:** Returns an ordered sequence of translations of the current page suitable for using on the link alternate tags.\
This is a simple version of `GetLanguageVariants` that only returns the relations that include this page.

**Examples:**
```razor
<head>
...
@{
  var variants = Model.GetHrefLangPages();

  if (variants.Any())
  {
    <link rel="alternate" hreflang="@(Model.GetCultureFromDomains()?.Substring(0,2))" href="@Model.Url(mode: UrlMode.Absolute)" />

    foreach (var variant in variants)
    {
      <link rel="alternate" hreflang="@(variant.GetCultureFromDomains()?.Substring(0,2))" href="@variant.Url(mode: UrlMode.Absolute)" />
    }
  }
}
...
</head>
```

**Note:**
This method is intended for use on multi-lingual sites where each language has its own set of nodes (e.g. Home, Home - DE, Home - FR), rather than a single set of nodes that use Umbraco's variant properties.

# Link Extensions
A number of extensions to handle the rendering of links in various formats.

## GetLink
**Description:** Displays a link anchor tag from a `Link` property.\
Only renders when the link is actually populated in the CMS (using the Single URL Picker field). Will also render the `target` attribute if that is set for the link.\
Has an optional parameter to provide the CSS class(es) to be added to the `a` tag.

**Examples**:

Render a standard link:
```razor
@Model.Link.GetLink(cssClass: "button") // if the markup provided was something like: <a href="#" class="button">Lorem Ipsum</a>
```

## GetLinkUrl
**Description:** Displays a link url if it is set.\
Only renders when the link is actually populated in the CMS (using the Single URL Picker field).

**Examples**:

A static asset image that is surrounded by a customisable link (so link name isn't used):
```razor
<a href="@Model.FacebookLink.GetLinkUrl()">
  <img src="/assets/img/social-facebook-white.svg">
<a/>
```

## SurroundWithLink
**Description:** Surrounds a HtmlString or string with a link anchor tag from a `Link` property.\
If link is not defined then only the HtmlString or string will display.\
Has an optional parameter to provide the CSS class(es) to be added to the `a` tag.

**Examples:**

Wrap heading text in a link:
```razor
<h2>@Model.Heading.SurroundWithLink(Model.Link)</h2> // renders as <h2><a href="...">Lorem Ipsum</a></h2>
```

Wrap image in a link:
```razor
@Model.Image.GetCroppedImage("300x400").SurroundWithLink(Model.Link) // renders as <a href="..."><img src="..."></a>
```

Wrap static image in a link:
```razor
@Html.Raw("<img src=\"/assets/img/social-facebook-white.svg\">").SurroundWithLink(Model.Link) // renders as <a href="..."><img src="..."></a>
```

## IsValidLink
**Description:** Verifies that the Link in the picker is set and that the page it links to is published (if it's not an external link).\

**Examples:**

Conditionally render a link with a wrapping `div`:
```razor
@if (Model.Link.IsValidLink())
{
  <div class="cta">
    @Model.Link.GetLink()
  </div>
}
```

## LinkBuilderCustomisation
**Description:** Event delegates used to customise the links from a project.\
Can be initialised from a `UserComponent` class in the consuming project.\
When set it will be run for every `GetLink` and `SurroundWithLink` call.

**Examples:**

Add a `rel` attribute to all external links:
```c#
LinkExtensions.OnLinkBuilderCustomisation += LinkExtensions_OnLinkBuilderCustomisation;
 
private void LinkExtensions_OnLinkBuilderCustomisation(TagBuilder tagBuilder, Link link = null, string url = null, string target = null)
{
  if (link?.Target == "_blank")
  {
    tagBuilder.MergeAttribute("rel", "nofollow");
  }
}
```

# Media Extensions
Extension methods to control the rendering of Media items.

## GetCroppedImageUrl
**Description:** Gets the crop URL for the media item using the website's image quality setting (set in Website Settings).\
Returns `null` when no image is chosen in the CMS (Media Picker).

**Examples:**

Get the cropped image URL for a background image:
```razor
<div style="background-image: url('@Model.Image.GetCroppedImageUrl("300x400")');">
</div>
```

Render a lazily loaded responsive image (where the `GetCroppedImage` extension method cannot be used):
```razor
<img data-srcset="
  @Model.Image.GetCroppedImageUrl("300x200") 300w,
  @Model.Image.GetCroppedImageUrl("600x400") 600w"
  data-src="@Model.Image.GetCroppedImageUrl("600x400")"
  sizes="auto"
  class="lazy-img"
  width="600"
  height="400"
  alt="@((Model.Image as Image)?.AltText)"
>
```

## GetCroppedImage
**Description:** Gets the `img` tag with the cropped media item using its alternative text and website's image quality setting (set in Website Settings).\
Won't render when no image is chosen in the CMS (Media Picker).
Works for images (JPEG, PNG) and SVG.\
Has optional parameters to pass in CSS class(es) and HTML attributes that should be addded to the `img` tag.

**Examples:**

Render image:
```razor
@Model.Image.GetCroppedImage("300x400") // renders as <img src="/media/34324/test.jpg?width=300&height=400&quality=70" alt="Lorem Ipsum >
```

Render image with CSS c;ass:
```razor
@Model.Image.GetCroppedImage("300x400", "grid-img") // renders as <img src="/media/34324/test.jpg?width=300&height=400&quality=70" alt="Lorem Ipsum class="grid-img" >
```

Render image with additional HTML attributes:
```razor
@Model.Image.GetCroppedImage("300x400", htmlAttributes: { data_test = "dolor" }) // renders as <img src="/media/34324/test.jpg?width=300&height=400&quality=70" alt="Lorem Ipsum data-test="dolor" >
```

## GetImage
**Description:** Gets the `img` tag with the media item using its alternative text and website's image quality setting and no cropping.\
Same functionality and parameters as `GetCroppedImage`, but won't crop the image.

**Examples:**

Render image:
```razor
@Model.Image.GetImage() // renders as <img src="/media/34324/test.jpg?quality=70" alt="Lorem Ipsum >
```

**Note:** should be used for images that can be chosen in the CMS, but should not be cropped (most often logo SVGs).

## GetImageUrl
**Description:** Gets the crop URL for the media item using the website's image quality setting and no cropping.\
Same functionality and parameters as `GetCroppedImageUrl`, but won't crop the image.

**Examples:**

Render image URL:
```razor
<div data-map-marker-url="@Model.MarkerImage.GetImageUrl()">
</div>
```

**Note:** should be used for images that can be chosen in the CMS, but should not be cropped (most often background or map marker SVGs).

# Partial View Extensions
Some extension methods to render partial views according to particular conventions.

## RenderElement
**Description:** Renders a partial view from a `IPublishedElement` by convention.\
Has optional parameters to specify the folder name to look in and pass `ViewData` from the parent view to the partial view.\
The name of the partial view has to match the document type alias of the `IPublishedElement` (e.g. `FooterAddress` object will look for `FooterAddress.cshtml` partial view).

**Examples:**

Render a specific element using a view in the `Views/Partials/FooterElements` folder:
```razor
@{ this.RenderElement(websiteSettings.FooterElements.FirstOrDefault(f => f is FooterAddress), "FooterElements"); }
```

## RenderElements
**Description:** Renders partial views from a set of `IPublishedElement` objects by convention.\
Has optional parameters to specify the folder name to look in.\
The name of the partial view has to match the document type alias of the `IPublishedElement` (e.g. `MyCustomElement` object will look for `MyCustomElement.cshtml` partial view).

**Examples:**

Render body elements in the order they are added in the CMS, using the partial views inside the `Views/Partials/BodyElements` folder:
```razor
@{ this.RenderElements(Model.BodyElements, "BodyElements"); }
```

# String Extensions
Extension methods to modify a `string` object.

## GetStringSplitByLines
**Description:** Gets the contents of a textarea in a list split by line breaks in an array.

**Examples:**

Get a list of email addresses that were entered in a textarea in the CMS with one address per line:
```c#
var toEmails = formComponent.EmailTo.GetStringSplitByLines();
```

## ShowTextWithLineBreaks
**Description:** Turns line breaks in regular text into html markup with line breaks and returns an `IHtmlString` object.

**Examples:**

Show address entered in a textarea in the CMS with each line on a different line in the HTML:
```razor
<div class="address">
  @Model.Address.ShowTextWithLineBreaks() // will render "1 Test Street\nTest Town" as "1 Test Street<br />Test Town"
</div>
```

## ReplaceSquareBracketsWithTag
**Description:** Replaces text between square brackets with specified HTML tags.
Has parameter to specify which tag to use and an optional parameter to pass additional HTML attributes for the wrapping tag.

**Examples:**

Render heading with some text in bolder font:
```razor
<h2>@Model.Heading.ReplaceSquareBracketsWithTag("strong")</h2> // renders "Lorem ipsum [dolor] sit amet" as <h2>Lorem ipsum <strong>dolor</strong> sit amet</h2>
```

Render heading with some text in `span` with a CSS class:
```razor
<h2>@Model.Heading.ReplaceSquareBracketsWithTag("span", "class=\"highlight\"")</h2> // renders "Lorem ipsum [dolor] sit amet" as <h2>Lorem ipsum <span class="highlight">dolor</span> sit amet</h2>
```

# UmbracoHelper Extensions
Extension methods for the `UmbracoHelper` instance available on each page.

## Coalesce
**Description:** Returns either the first string when not empty, otherwise the second string.

**Examples:**

Display local property or fall back to global property:
```razor
@Umbraco.Coalesce(Model.Heading, websiteSettings.GlobalHeading)
```

**Note:** it's advised to now use the built-in `Html.Coalesce` extension method instead which does the same thing.

## GetFileHash
**Description:** Gets SHA256 file hash for the specified file.\
Used to add a hash to the static assets URLs to clear the browser cache.

**Examples:**

Add hash as querystring to static CSS bundle file:
```razor
<link href="assets/css/main.css?hash=@Umbraco.GetFileHash("/assets/css/main.css")" /> // renders href as "/assets/css/main.css?hash=DA1CC0B5FB4E777FE556FB8D61168C"
```

# Url Extensions
A number of extension methods for formatting URLs.

## SetUrlParameter
**Description:** Sets a query parameter in the provided URL.

**Examples:**

Add `page` querystring to URL:
```razor
@(Request.Url.ToString().SetUrlParameter("page", page - 1)) // renders as "https://www.example.com/my-page?page=2
```

## ToAbsoluteUrl
**Description:** Turns relative URL into an absolute URL using the current request host.

**Examples:**

Turn relative URL for OGP image to absolute URL:
```razor
<meta property="og:image" content="@(ogpGraphImage?.GetCroppedImageUrl("1200x1200").ToAbsoluteUrl())" /> // renders as "https://www.example.com/media/123454/ogp.jpg?width=1200&height=1200&quality=70"
```

## UrlAbsoluteWithParameters
**Description:** Gets the absolute url of this page along with some query string parameters.\
This is useful when e.g. when we want to keep the page parameter on the canonical url of a page.

**Examples:**

Set canonical URL with `page` parameter:
```razor
<link rel="canonical" href="@Request.UrlAbsoluteWithParameters({ $"page={currentPage}" })" /> // render href as https://www.example.com/my-page?page=1
```

## SetParameter
**Description:** Updates a parameter in the query string. Adds the parameter if it doesn't exist.\
Same functionality as `SetUrlParameter`, but this applies to a `Uri` object instead.

**Examples:**

Add `page` querystring to URL:
```razor
@Request.Url.SetParameter("page", page - 1) // renders as "https://www.example.com/my-page?page=2
```

## SetOnlyParameter
**Description:** Clears the existing query string and adds a single parameter to it.

**Examples:**

Get URL with a `category` filter parameter (clearing any previous filter parameters from the current request URL):
```razor
@Request.Url.SetOnlyParameter("category", category) // renders as "https://www.example.com/my-page?category=lorem
```

# ViewDataDictionary Extensions
Some extension methods to modify the `ViewData` object when passed between views.

## Clone
**Description:** Clones the existing `ViewDataDictionary` into a new object.

**Examples:**

Create a cloned `ViewData` object to extend and pass into a partial view:
```razor
@{
  var viewData = ViewData.Clone().Extend(new KeyValuePair<string, object>("IsFooter", true));
}

@Html.Partial("Footer", websiteSettings, viewData)
```

## Extend
**Description:** Extends the existing ViewDataDictionary with the specified items.

**Examples:**

Extend `ViewData` object to before passing it into a partial view:
```razor
@{
  var viewData = ViewData.Clone().Extend(new KeyValuePair<string, object>("IsFooter", true));
}

@Html.Partial("Footer", websiteSettings, viewData)
```