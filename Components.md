The package contains a number of components that register within Umbraco to handle some common tasks that apply to most sites.

Namespace: `HappyPorch.UmbracoExtensions.Core.Components`

# AllowDeletionComponent
Nodes that use a document type containing a property with the alias `AllowDelete` will be checked before that node is being deleted and the deletion is cancelled when the value is not `true`.\
This is used to prevent the accidental deletion of critical nodes on a site like the home page or website settings nodes.

# ErrorPagesComponent
When the `Website Settings` or `Error Page` nodes are saved and/or published this component checks two things:
- Ensure that only one `Error Page` using a specific status code (e.g. 404, 500) exists. When trying to save a duplicate it will prevent this and show an error message.
- When publishing it will generate and update the static error pages for the site:
  - Create a `404.aspx` and `500.aspx` file that contains some code to load the correct HTML content when serving that file based on the request domain (to handle multi-domain sites).
  - Create `404-[home node name].html` and `500-[home node name].html` files for each `Error Page` that contain the static rendered HTML for the error pages to allow them to be served by IIS even when there is a DB or Umbraco error happening.

# ImageProcessorComponent
Registers a `ValidatingRequest` event handler for `ImageProcessor` that deals with removing "empty" querystring values before passing it on for actual processing. This is to prevent `ImageProcessor` from creating duplicate image crops in the cache if the same image is requested with a different timestamp appended to the querystring (which sometimes happens with the equalizer JS code in the Foundation frontend framework).

# MediaDeletionComponent
When deleting a media item this component will rename the associated file by prepending it with `deleted--`. This to prevent any deleted media item (that still sits in the recycle bin) from being indexed by search crawlers.\
When a deleted media item is restored it will remove the prefix again from the filename so the media item will be working again like before.

# RemoveDashboardComponent
Removes one of the default dashboards (Content Dashboard) from the Umbraco site as we don't want to show that content to CMS users.

# RoutingComponent
Registers a few default routes that are used by the [[controllers|Controllers]] in this package.

# SubscribeToEditorModelEventsComposer
Registers a `EditorModelEventManager.SendingContentModel` event handler that will deal with hiding certain tabs for non-admin users, hide certain properties for specfic users groups (based on the property description containing a placeholder like `[HideForEditors]`).