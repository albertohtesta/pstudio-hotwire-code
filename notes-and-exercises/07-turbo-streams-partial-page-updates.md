# Turbo Streams: Partial Page Updates

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `07-stream-bait-count` directory of the code bundle.

## Visual Cue

![07-turbo-streams](images/07-turbo-streams.jpg)

## Turbo Frames vs. Turbo Streams 🤔

Turbo Frames are fairly restrictive in that they can only update one DOM element and it must be a `turbo-frame` with a matching DOM ID. You could think of a Turbo Frame as being like a paring knife that neatly cuts out part of a page.

Turbo Streams, by contrast, are more versatile. They can change multiple DOM elements in seven different ways (see below) and those elements need not be Turbo Frames. The target of a Turbo Stream can be any HTML element that has a unique DOM ID. In this way, a Turbo Stream is more like a Swiss Army Knife: it can cut, saw, tweeze, crimp, etc. pretty much anything you put in its way.

## Turbo Stream Actions

In the `create.turbo_stream.erb` template, we generated the `<turbo-stream>` responses using two Turbo Stream actions: `replace` and `update`. Here's a quick rundown of the seven possible actions and what they do:

- **append** adds the content to the end of the target element without changing its existing contents. For example, you want to add something to the bottom of a list.

- **prepend** adds the content to the beginning of the target element without changing its existing contents. For example, you want to add something to the top of a list.

- **remove** removes the target element. Boom, gone!

- **replace** completely replaces the target element with the given content. For example, we used it to replace an outdated section of a page (a bait) with updated content.

- **update** only replaces the content of the target element with the given content. For example, we used it to replace a number within a `<div>` element, but not the entire `<div>`.

- **before** inserts the given content before the target element. For example, you want to put a high-priority item before a lower-priority item.

- **after** inserts the given content after the target element. For example, you want to put a February item after a January item.

The `turbo_stream` helper [defines methods](https://github.com/hotwired/turbo-rails/blob/main/app/models/turbo/streams/tag_builder.rb) for all these actions.

## Stream Action Methods Accept Any Rendering Options

We replaced a bait element on the page by rendering a bait, like so:

```erb
<%= turbo_stream.replace @bait, @bait %>
```

And because the second argument is an ActiveRecord object, Rails follows the typical naming conventions to render a matching `baits/_bait.html.erb` template.

Alternatively, you can pass any standard rendering options and they'll be passed straight through to `render`. So, for example, you could explicitly pass the options `partial` and `locals` like so:

```erb
<%= turbo_stream.replace @bait,
       partial: "baits/bait", locals: { bait: @bait } %>
```

Basically anything you can pass `render` can be passed as the second argument to the `turbo_stream` action methods.

## Stream Action Methods Also Accept Blocks

Another alternative is to pass a block to `replace` and `update` (and other methods of the `turbo_stream` object). If a block is given, the contents in the block are used to replace or update the target element. For example, instead of doing this:

```erb
<%= turbo_stream.replace @bait, @bait %>

<%= turbo_stream.update "tackle_box_items_count",
      current_user.tackle_box_items.size %>
```

You could pass blocks instead:

```erb
<%= turbo_stream.replace @bait do %>
  <%= render @bait %>
<% end %>

<%= turbo_stream.update "tackle_box_items_count" do %>
  <%= current_user.tackle_box_items.size %>
<% end %>
```

Notice that in the case of replacing the bait, in the block we had to explicitly call `render` to render the `baits/_bait.html.erb` partial template. Whereas with updating the tackle box items count, the block's content is simply the new count.

## Rendering Turbo Streams Inline

We rendered the Turbo Streams using a dedicated `create.turbo_stream.erb` template file. However, it's worth mentioning that you can render a simple Turbo Stream response inline in controller actions.

For example, if when creating a tackle box item we only needed to replace the bait (not also update the tackle box item count), then in the `TackleBoxItemsController#create` action we could do this:

```ruby
render turbo_stream: turbo_stream.replace(@bait, @bait)
```

This works fine for simple, single-action responses. For anything beyond that, you'll need to create a dedicated template file.

## Dive Deeper

For future reference, you may want to bookmark the official [Turbo Streams Handbook](https://turbo.hotwired.dev/handbook/streams) and [Reference](https://turbo.hotwired.dev/reference/streams).

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
