# Broadcasting Real-Time Updates

## Code Snapshot

A snapshot of where the code stands at the end of the videos is in the `19-broadcasting-catches` directory of the code bundle.

## Visual Cue

![19-broadcasting-catches](images/19-broadcasting-catches.jpg)

## Is Redis Running?

Hotwire uses Action Cable under the hood to broadcast real-time updates over WebSockets. And by default, Action Cable is configured to use Redis as the publish/subscribe server.

So now that we're broadcasting updates, you'll need to make sure you have a Redis server running on your computer. If you skipped that [installation step](https://online.pragmaticstudio.com/courses/hotwire/steps/2#redis), now's the time to do it! 😀

## Where Does Action Cable Fit In?

When Rails 5 was released, it included [Action Cable](https://guides.rubyonrails.org/action_cable_overview.html) as the default answer for how to build real-time features using WebSockets. Action Cable gives you a set of high-level abstractions for managing connections, setting up channels, publishing messages, and so forth. But with Action Cable you end up writing some fairly boilerplate code on the client and the server. And while it's a step up from working directly with WebSockets, with Action Cable you still have to write fairly low-level code to implement real-time features.

Turbo gives us a set of even higher-level methods that use Action Cable under the hood to deliver real-time updates. For example, the `turbo_stream_from` method sets up everything you need on the client side. Then on the server-side you just need to call the appropriate `broadcast_xxx` method. For the vast majority of cases, it's that simple. And that's the benefit of having good abstractions. 👍

## Update and Destroy Catches from Console

As we saw in the video, creating catches in a Rails console session broadcasts the update to everyone looking at the "Activity" page. The same holds true if you update or delete a catch from a Rails console.

Go ahead and give it a try!

```ruby
catch = FishCatch.last

catch.update!(weight: 30)
catch.update!(length: 50)

catch.destroy
```

## Broadcasting to Private Channels 🕵️‍♀️

Suppose you were competing in a fishing derby where each angler is on a team. And so you wanted a "Team Activity" page that only showed real-time updates of catches made by members of your team, not all anglers.

In terms of the data model, a user would belong to a team:

```ruby
class User < ApplicationRecord
  belongs_to :team
end
```

And a team would have many users:

```ruby
class Team < ApplicationRecord
  has_many :users
end
```

Then when the "Team Activity" page is rendered, it needs to subscribe to your team's _private activity_ channel, rather than the _public_ activity channel. To do that, you would specify the team when calling the `turbo_stream_from` helper, like so:

```erb
<%= turbo_stream_from current_user.team, "activity" %>
```

This generates a stream (channel) name such as `team:7:activity`, for example.

Then when a team member logs a new catch, you need to broadcast an update to that team's private channel (`team:7:activity`, for example). To do that, you would specify the stream name using an array syntax, like so:

```ruby
after_create_commit -> {
  broadcast_prepend_later_to [self.user.team, "activity"],
    target: "catches",
    partial: "activity/fish_catch"
}
```

Note that `self` within these callbacks refers to a `FishCatch` instance. And so `self.user.team` returns the team of the user who created the catch.

Similarly, here's how you'd broadcast to the team's private channel when a catch is updated or destroyed:

```ruby
after_update_commit -> {
  broadcast_replace_later_to [self.user.team, "activity"],
    target: "#{dom_id(self)}_details",
    partial: "activity/catch_details"
}

after_destroy_commit -> {
  broadcast_remove_to [self.user.team, "activity"]
}
```

In this way, the broadcasts are "scoped" to a specific team. And it's important to be mindful of scoping broadcasts where appropriate as a security strategy. 🤔

## Broadcasting Conventions

You can greatly reduce the amount of broadcasting code you have to write in cases where you're able to follow a few simple conventions. After all, Rails is big on conventions.

As an example, suppose you wanted the [Users](http://localhost:3000/users) page to update in real-time whenever a new user joins. To do that, the `users/index.html.erb` template would need to subscribe to a `users` channel:

```erb
<%= turbo_stream_from "users" %>

<div class="users" id="users">
  <%= render @users %>
</div>
```

Notice that the users are rendered in a DOM element with an `id` of `users` that a Turbo Stream can target.

By convention, Rails will use the `users/_user.html.erb` partial to render each user in the `@users` collection. And that partial needs to wrap the user's info in a DOM element whose `id` is the `dom_id` of the user:

```erb
<%= tag.div id: dom_id(user) do %>
  <div class="user">
    <div class="username">
      <%= user.username %>
    </div>
    <div class="created">
      <%= time_ago_in_words(user.created_at) %>
    </div>
  </div>
<% end %>
```

Then in the `User` module, the callbacks are very succinct:

```ruby
class User < ApplicationRecord
  after_create_commit -> {
    broadcast_prepend_later_to "users"
  }

  after_update_commit -> {
    broadcast_replace_later_to "users"
  }

  after_destroy_commit -> {
    broadcast_remove_to "users"
  }
end
```

Notice there's no need to specify a `target` or `partial`. By convention, the `target` will be set to the plural name of the model (`users`) and the `partial` will be set to `users/user`. Follow the conventions, and both of these can be derived from the model name.

Want to simplify this even further? You can replace the three callbacks above with this one-liner:

```ruby
broadcasts_to ->(user) { "users" }, inserts_by: :prepend
```

This is golden when the naming conventions line up. 👌

When they don't line up so nicely, you'll just need to override the defaults. For example, when broadcasting catches from the `FishCatch` model, we had to specify the `target` and `partial` like so:

```ruby
after_create_commit -> {
  broadcast_prepend_later_to "activity",
    target: "catches",
    partial: "activity/fish_catch"
}
```

Without overriding `target`, the default would be `fish_catches`. And without overriding `partial`, the default would be `fish_catches/fish_catch`.

Anyway, take advantage of the built-in conventions when you can, and selectively override them when necessary.

## Broadcasting from a Controller Action

It's worth noting that you can broadcast a Turbo Stream to a channel from within a controller action, rather than from a model callback.

For example, in the `create` action of the `FishCatchesController`, after the new catch has been successfully saved you could broadcast a Turbo Stream to prepend the new catch to the timeline like so:

```ruby
@fish_catch.broadcast_prepend_later_to("activity",
  target: "catches",
  partial: "activity/fish_catch"
)
```

Similarly, you could call `broadcast_xxx` methods from within the `update` and `destroy` actions as appropriate.

Just keep in mind: Unlike a model callback that's tripped automatically regardless of where the create/update/destroy was initiated, broadcasting from a controller action only happens when a request is sent to that action. That is, model callbacks are globally tripped whereas controller actions are localized to a specific web request.

## Dive Deeper

The [Broadcastable](https://github.com/hotwired/turbo-rails/blob/main/app/models/concerns/turbo/broadcastable.rb) module defines all the broadcast-related methods that get mixed into every ActiveRecord class.

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
