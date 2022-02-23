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

# 