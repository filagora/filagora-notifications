---
title: Notify the staff who hold a category
weight: 30
description: Send staff alerts to the people who hold an access key and want them, instead of to one shared address.
doc_type: how-to
---

You end up with moderation or other staff alerts that go to each person who holds the access key and has not switched the alert off, instead of to a shared mailbox.

## Before you start

- `filagora/filagora-notifications` installed.
- An access key your staff already hold, such as `filagora.forums.moderate`.

## Steps

1. Register a staff category with the access key it needs. A staff category without a key is refused:

   ```php
   use Filagora\Notifications\Category;
   use Filagora\Notifications\Enums\CategoryKind;
   use Filagora\Notifications\Enums\NotificationChannel;

   new Category(
       id: 'moderation.new_report',
       label: 'New reports',
       channels: [NotificationChannel::EMAIL, NotificationChannel::PUSH],
       kind: CategoryKind::STAFF,
       access: 'filagora.forums.moderate',
   );
   ```

   Only people who hold the key are offered the category, so moderators see their alerts and no one else does.

2. Tell the package who holds a key. Access is answered one person at a time, so bind a `StaffAudience` that lists the holders. The default lists no one:

   ```php
   use Filagora\Notifications\Contracts\StaffAudience;

   final class ModeratorAudience implements StaffAudience
   {
       public function holding(string $access): iterable
       {
           return \App\Models\User::query()->where('is_moderator', true)->get();
       }
   }
   ```

   ```php
   $this->app->bind(StaffAudience::class, ModeratorAudience::class);
   ```

3. Find the people to notify:

   ```php
   use Filagora\Notifications\Services\Recipients;

   $people = app(Recipients::class)->for('moderation.new_report', NotificationChannel::EMAIL);

   Notification::send($people, new NewReport($report));
   ```

   `Recipients` drops anyone who switched the category off on that channel, or whose email is suppressed. Use `byChannel('moderation.new_report')` to get the people for every channel at once.

## Check it worked

A moderator who has the alert on appears in `for()` for the email channel. After they turn the category off, or their address is suppressed, they no longer do.

## Related

- [Register a notification category](/docs/packages/notifications/register-a-notification-category/)
- [Notifications package reference](/docs/packages/notifications/)
