---
title: Register a notification category
weight: 10
description: Add a kind of notification people can choose about, and check their choice before you send anything optional.
doc_type: how-to
---

You end up with a notification category that appears in people's settings, with a default, and with code that asks whether to send before it mails, pushes or adds a bell entry.

## Before you start

- `filagora/filagora-notifications` installed, with its migrations run or adopted.
- A package or application with a service provider.

## Steps

1. Register the category in your service provider's `boot` method:

   ```php
   use Filagora\Notifications\Category;
   use Filagora\Notifications\Enums\NotificationChannel;
   use Filagora\Notifications\NotificationCategories;

   $this->app->make(NotificationCategories::class)->register(new Category(
       id: 'shop.order_shipped',
       label: 'Order shipped',
       channels: [NotificationChannel::EMAIL, NotificationChannel::PUSH],
       defaults: ['push' => false],
   ));
   ```

   The id is stored in preference rows and in signed links, so never rename one. `label` is plain text or a language key. `channels` lists where the category can be delivered: `EMAIL`, `PUSH` and `IN_APP`. A category is on for each channel unless `defaults` says otherwise, so this one is on for email and off for push until a person turns it on. The first registration of an id wins, so a site's own beats a package's.

2. Ask before you send anything optional:

   ```php
   use Filagora\Notifications\Services\Preferences;

   if (app(Preferences::class)->canDeliver($user, 'shop.order_shipped', NotificationChannel::EMAIL)) {
       $user->notify(new OrderShipped($order));
   }
   ```

   `canDeliver()` is the one question to ask: it covers the person's choice and, for email, suppression of an address that bounced or complained. Required mail such as verification and password resets does not ask.

3. Choose how a person is offered the category. The `kind` argument is `USER` (the person chooses, the default), `STAFF` (only people who hold an access key are offered it) or `REQUIRED` (always delivered and shown locked).

4. Build a settings page from the person's choices. `Preferences::matrix($user)` returns everything the page needs, and `set()` and `setMode()` store a choice:

   ```php
   app(Preferences::class)->set($user, 'shop.order_shipped', NotificationChannel::PUSH, true);
   ```

## Check it worked

`canDeliver()` returns `true` for email and `false` for push for a new person. After `set()` to `true` for push, it returns `true` for push too, and a `PreferenceChanged` event fires.

## Related

- [Let people unsubscribe by link](/docs/packages/notifications/let-people-unsubscribe-by-link/)
- [Notify the staff who hold a category](/docs/packages/notifications/notify-the-staff-who-hold-a-category/)
- [Notifications package reference](/docs/packages/notifications/)
