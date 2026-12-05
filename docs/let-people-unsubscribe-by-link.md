---
title: Let people unsubscribe by link
weight: 20
description: Add signed unsubscribe links and one-click headers to your emails so a person can switch a category off from the mail.
doc_type: how-to
---

You end up with emails that carry a signed unsubscribe link and the `List-Unsubscribe` headers, and a page that switches the category off for email.

## Before you start

- `filagora/filagora-notifications` installed.
- A [registered category](/docs/packages/notifications/register-a-notification-category/) that allows it: only a category registered with `unsubscribable: true` can be switched off by a link, and only on email.

## Steps

1. Mark the category as unsubscribable when you register it:

   ```php
   new Category(
       id: 'shop.order_shipped',
       label: 'Order shipped',
       unsubscribable: true,
   );
   ```

2. Turn the routes on. They are off by default. In `config/filagora-notifications.php`, set `routes.enabled` to `true`. The page and the one-click POST live outside the web group, so they use no session or CSRF token, and the signature decides. The path is `email-preferences/unsubscribe/{user}/{category}`, which keeps links a site has already mailed working.

3. Add the headers and the link when you build the mail:

   ```php
   use Filagora\Notifications\Services\Unsubscribe;

   public function toMail(object $notifiable): MailMessage
   {
       $message = (new MailMessage)->line('Your order has shipped.');

       return app(Unsubscribe::class)->decorate($message, $notifiable, 'shop.order_shipped');
   }
   ```

   `decorate()` adds the `List-Unsubscribe` headers. To put the link in the body yourself, use `url($user, $category)`. For a one-click address, use `oneClickUrl($user, $category)`.

4. Replace the confirmation page if you want your own. Point `unsubscribe.view` in the config at your view.

## Check it worked

Send yourself the mail and look for the link and the `List-Unsubscribe` header. Open the link: the page confirms, and `canDeliver()` for that category on email now returns `false` for you.

## Related

- [Register a notification category](/docs/packages/notifications/register-a-notification-category/)
- [Notifications package reference](/docs/packages/notifications/)
