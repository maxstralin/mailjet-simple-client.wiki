# IMailjetEmailClient
An opinionated  client for sending emails, implementing `SendAsync(IEmailMessage)` and `SendAsync(IEnumerable<IEmailMessage>)`
# IMailjetSimpleClient
An un-opinionated client implementing `SendRequestAsync(IRequestFactory)` for sending any type of request implementing `IRequestFactory`. Use the [existing requests](https://github.com/maxstralin/mailjet-simple-client/tree/master/src/Mailjet.SimpleClient.Core/Models/Requests) or create your own `IRequestFactory`.

**Example usage**

From `MailjetEmailClient`
```csharp
public async Task<ISendEmailResponse> SendAsync(IEnumerable<IEmailMessage> emailMessages)
{
    var res = await client.SendRequestAsync(new SendEmailRequest(emailMessages, Options));
}
```