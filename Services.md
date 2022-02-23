The package contains a few service classes that are used or can be used for different common tasks.

Namespace: `HappyPorch.UmbracoExtensions.Core.Services`

# EmailService
Used to send out emails using the site's SMTP settings.

## SendEmail
**Description:** Send an email using default SMTP settings.\
Has parameters to pass in things like sender, recipient email address, CC/BCC addresses, subject, email content and any attachment files.

**Examples:**

Send email from a contact form controller action:
```c#
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Submit(ContactFormViewModel model)
{
  ...

  var body = new StringBuilder();
  body.AppendLine($"<p><b>From:</b> {model.FullName} </p>");
  body.AppendLine($"<p><b>Company:</b> {model.Company} </p>");
  body.AppendLine($"<p><b>Email:</b> {model.Email} </p>");
  body.AppendLine($"<p><b>Message:</b> {model.Message} </p>");
  body.AppendLine($"<p><b>This enquiry was sent from:</b> <a href=\"{pageUrl}\"> {pageUrl} </a> </p>");

  var toEmails = formComponent.EmailTo.GetStringSplitByLines();
  var ccEmails = formComponent.EmailCc.GetStringSplitByLines();
  var bccEmails = formComponent.EmailBcc.GetStringSplitByLines();

  EmailService.SendEmail(websiteSettings.EmailFrom, toEmails, formComponent.EmailSubject, body.ToString(), ccEmails, bccEmails, true, replyTo: model.Email, replyToName: model.FullName);

  ...
}
```

Send email which includes any submitted files (e.g. uploaded on a contact form):
```c#
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Submit(JobApplicationFormViewModel model, IEnumerable<HttpPostedFileBase> application_attachments)
{
  ...

  EmailService.SendEmail(websiteSettings.EmailFrom, toEmails, formComponent.EmailSubject, body.ToString(), files: application_attachments, replyTo: model.Email, replyToName: model.FullName);

  ...
}
```

# ErrorPageService
Service class used to generate the static error pages that are generated in the `ErrorPagesComponent`.\
Is only used within this package, so no need to integrate it separately on a site build.

# SiteMapService
Service class used to generate the XML sitemap content that is used in the `SiteMapController`.\
Is only used within this package, so no need to integrate it separately on a site build.