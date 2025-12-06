# Turbo Frames: A First Look

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `05-frame-bait` directory of the code bundle.

## Visual Cue

![05-turbo-frames](images/05-turbo-frames.jpg)

## Fishing's Not Your Thing? Don't Sweat It.

We chose a fishing theme because it's lighthearted, fun, and something we love to do. But the domain doesn't matter.

The Baits page could just as well be a storefront where you add/remove products to a shopping cart. 👟 🧦 🛒 Or a lunch order where you add/remove menu items. 🌮 🍕 🥤 Or basically any page where you have a list of things and you interact with one thing to dynamically change its status.

The key takeaway is how you can use Turbo Frames to update a specific part of a page. The details of what's on the page are irrelevant.

## No More Jumpy Page Syndrome

In addition to the performance advantages of Turbo Frames, you may have noticed that clicking add/remove no longer jumps to the top of the page. Because, well, the page isn't being reloaded.

## Visualizing Turbo Frames

To make it easy to see which parts of a page are wrapped in a Turbo frame, we defined CSS rules that target `<turbo-frame>` elements and styles them with a dashed blue border. The rules are disabled by default, but you can enable them by uncommenting the following near the top of the `app/assets/stylesheets/custom.css` file:

```css
turbo-frame:not(:empty) {
  @apply block border-2 border-dashed border-blue-800;
}

turbo-frame::before {
  @apply inline-block relative -top-4 -right-4 p-1 bg-white text-sm text-blue-800 border border-blue-800 content-[attr(id)];
}
```

Then if you reload you should see each Turbo Frame surrounded by a dashed blue line and annotated with the Turbo Frame's id.

This isn't significantly helpful just yet, but having a way to visualize the frames on a page can come in handy later as we create more frames. Feel free to turn it on (and off) whenever you find it helpful. And yeah, make it any color and size you want! 🎨

## Shorthand Syntax

In the video, we rendered the `baits/_bait.html.erb` partial like so:

```ruby
render @bait
```

That's shorthand for doing this:

```ruby
render partial: "baits/bait", object: @bait
```

In both cases, inside the partial the `bait` variable references `@bait`.

## Turbo Frames and HTML Tables

An important caveat: You can't put Turbo Frames inside of an HTML table element, such as on each row of a table. HTML is strict about the types of elements that are allowed within tables. And `<turbo-frame>` isn't a valid element inside a table. 😞

The workaround is to use HTML `divs` rather than tables in cases where you need to wrap tabular rows of data in Turbo Frames.

## What's a Counter Cache?

Each bait on the Baits page has a popularity which is simply the number of tackle boxes which include that bait. The more tackle boxes that have that bait, the more popular it is.

Running a separate query to count how many tackle box items belong to each bait would be inefficient. N+1 queries, anyone? Instead we use a standard ActiveRecord counter cache. Although not related to Hotwire, you might be curious how a counter cache works.

First, in the `TackleBoxItem` model you'll notice we declared the `bait` association with the `counter_cache` option set to `true`, like so:

```ruby
belongs_to :bait, counter_cache: true
```

This works in conjunction with the `baits` database table having an integer column named `tackle_box_items_count`. And indeed, if you look at the migration that creates the `baits` table, you'll see that it adds the required column:

```ruby
create_table :baits do |t|
  ...
  t.integer :tackle_box_items_count, default: 0
end
```

As a result, the `Bait` model has a corresponding attribute named `tackle_box_items_count`.

Here's the nifty part: Rails then automatically keeps the value of the `tackle_box_items_count` attribute up to date for us. When a bait is added to a tackle box, `tackle_box_items_count` automatically increments. And when a bait is removed from a tackle box, the value of that attribute automatically decrements.

So to display the popularity of a bait, in the `baits/_bait.html.erb` partial we simply render the value of the `tackle_box_items_count` attribute, like so:

```erb
<%= bait.tackle_box_items_count %>
```

Easy, peasy! And no N+1 queries. 👍

## Dive Deeper

There's a lot more to Turbo Frames that we'll explore throughout the course. But for future reference, you may want to bookmark the official [Turbo Frames Handbook](https://turbo.hotwired.dev/handbook/frames) and [Reference](https://turbo.hotwired.dev/reference/frames).

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
