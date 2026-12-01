# Webhooks

ASP.NET ZERO has built-in webhook system designed with pub/sub pattern. 

In **Webhook Subscriptions** page, you can see all of your webhook subscriptions:

<img src="images/feature-webhooks-1.png" alt="Audit logs" class="img-thumbnail" />

You can click a row to see detail of a subscription.

<img src="images/feature-webhooks-2.png" alt="Audit logs" class="img-thumbnail" />

In **Webhook Subscription Detail** page, you can edit, activate or deactivate a subscription. You can also see all webhook send attempts that your subscription received. 

<img src="images/feature-webhooks-3.png" alt="Audit logs" class="img-thumbnail" />

You can resend a webhook with same parameter or view webhook event.

<img src="images/feature-webhooks-4.png" alt="Audit logs" class="img-thumbnail" />

In  **Webhook Event Detail** page, you can see the detail of a created webhook. And you can see all send attempts for all of your subscriptions.

For more information. You can check [ASP.NET Boilerplate webhook documentation](https://aspnetboilerplate.com/Pages/Documents/Webhook-System).

### Sending a Test Event

Use **Send test event** in the actions menu of the subscription detail page to check an endpoint without waiting for a real event. Select `App.TestWebhook` for a simple ping, or one of the events the subscription receives to get a sample payload of that event. The test is sent once, without retries, and its result appears in the send attempts list like any other attempt. It also works for an inactive subscription.

<img src="images/feature-webhooks-5.png" alt="Webhook subscription actions menu" class="img-thumbnail" />

<img src="images/feature-webhooks-6.png" alt="Send test event" class="img-thumbnail" />

A test request carries the `abp-webhook-test: true` header, so your endpoint can ignore it instead of acting on sample data. The body has the same shape and signature as a real webhook. Resending a failed test attempt from the send attempts list keeps the header.

The sample payloads are created by `WebhookTestPayloadProvider` in the `Core` project. If you add your own webhook definitions, add a sample for them there; until then, they get a generic test payload.

This action requires the `Pages.Administration.WebhookSubscription.SendTestWebhook` permission.

### Resending Failed Events

When an endpoint was down for a while, use **Resend failed events** in the actions menu instead of resending attempts one by one. Select a date range, and every event that this endpoint has not accepted with a 2xx response in that range is sent again, starting with the events whose last attempt is the oldest. An event that failed a few times and then succeeded is not resent, and neither are test events.

<img src="images/feature-webhooks-7.png" alt="Resend failed events" class="img-thumbnail" />

- Each event is sent once, without retries. Failed resends are listed as new send attempts.
- Events that are still being retried automatically are skipped, so that they are not delivered twice. A failed event is retried until it has more than `MaxSendAttemptCount` attempts (5 by default, set with `Configuration.Webhooks.MaxSendAttemptCount`), with a longer wait before each retry. Until its retries are used up, an event is resent only when its last attempt is older than the longest of these waits (16 minutes with the default settings).
- Up to 500 events are queued in one run (`AppWebhookConsts.MaxFailedEventResendCount`). If more failed, the result tells you how many were left; run it again after the queued ones have been sent. Events that were just tried move to the end of the line, so the next run picks up the rest even if the endpoint keeps rejecting the first ones.
- The range goes back at most 30 days (`AppWebhookConsts.MaxFailedEventResendDays`). An earlier start date sent to the API is moved up to that limit.
- The subscription must be active.

An event can still arrive more than once, for example when you run **Resend failed events** a second time before the queued sends have run, or resend a single attempt while the original send is still retrying. The `Id` in the payload is the id of the webhook event and stays the same on every resend, so use it to ignore duplicates on your endpoint.

This action requires the `Pages.Administration.Webhook.ResendWebhook` permission, the same one used to resend a single attempt.

## Next

- [Rate Limiting](Features-Rate-Limiting)