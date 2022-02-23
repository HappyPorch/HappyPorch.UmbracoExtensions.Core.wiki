Most sites will use ReCaptcha on any custom contact forms to prevent spam being submitted. There are a number of helper methods that are defined for it here.

Namespace: `HappyPorch.UmbracoExtensions.Core.Recaptcha`

# Recaptcha
Contains some helper methods for validating a ReCaptcha.

## Validate
**Description:** Validates the `g-recaptcha-response` value provided in the request's form values using the Google ReCaptcha API.\
The API's secret key for this should be defined in the `web.config` in `appSettings` under the key `RecaptchaSecretKey`.

**Examples:**

Validate the ReCaptcha in a form submission controller action:
```c#
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Submit(ContactFormViewModel model)
{
  if (!ModelState.IsValid)
    return CurrentUmbracoPage();

  var recaptchaCheck = Recaptcha.Validate();
  
  if (!recaptchaCheck.Success)
  {
    TempData["ShowRecaptchaValidation"] = true;
    return CurrentUmbracoPage();
  }

  ...
```

# RecaptchaHtmlHelper
Contains some extension methods for the `HtmlHelper` class to include any ReCaptcha scripts on a page.

## reCaptcha
**Description:** Renders the `div` element with the `data-sitekey` attribute containing the site's API key.\
Has an optional parameter to also render the ReCaptcha JS script tag (defaults to `true`).
The API's site key for this should be defined in the `web.config` in `appSettings` under the key `RecaptchaSiteKey`.

**Examples:**

Render ReCapthca tag on a form page (with the script being included elsewhere using the `reCaptchaScript` method):
```razor
@using (Html.BeginUmbracoForm<ContactFormController>("Submit", FormMethod.Post))
{
  ...

  @Html.reCaptcha(false)

  <button type="submit">Submit</button>
}
```

## reCaptchaScript
**Description:** Renders the ReCaptcha JS script tag only.

** Examples:**

Render ReCaptcha JS script:
```razor
@Html.reCaptchaScript() // renders <script type="text/javascript" src="https://www.google.com/recaptcha/api.js"></script>
```