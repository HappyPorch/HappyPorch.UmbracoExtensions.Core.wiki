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