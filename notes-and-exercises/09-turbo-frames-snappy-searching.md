# Turbo Frames: Snappy Searching

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `09-search-baits-frame` directory of the code bundle.

## Data Attribute Placement

In the video, we added the `data-turbo-action` attribute to the search form, like so:

```erb
<%= form_with(url: baits_path, method: :get,
      data: { turbo_frame: "results", turbo_action: "advance" }) do |f| %>
```

Alternatively, because the search form is targeting a Turbo Frame, you could add the `data-turbo-action` attribute to the Turbo Frame itself:

```erb
<%= turbo_frame_tag "results", data: { turbo_action: "advance" } do %>
```

Either way works equally well, but it seemed more intuitive to us to add the attribute to the form.

## Showing Baits Needs to Break Out of the Frame

All the baits are once again wrapped in a Turbo Frame, this time a larger frame with an `id` of `results`. As such, when clicking a bait's name or image you need to break out of that `results` frame and navigate to the `show` page.

To do that, in the `_bait.html.erb` partial change each link to have a `data-turbo-frame` attribute set to a value of `_top`, like so:

```erb
<%= link_to image_tag(bait.image), bait, data: { turbo_frame: "_top" } %>

<%= link_to bait.name, bait, data: { turbo_frame: "_top" } %>
```

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
