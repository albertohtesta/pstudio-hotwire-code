# Filtering and Sorting Datatables

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `16-filtering-and-sorting` directory of the code bundle.

## Autoscrolling

Depending on the height of your browser window and how many catches you're showing per page, you may need to manually scroll back to the top of the list after clicking the pagination links.

You can fix this by adding two attributes to the `catches` Turbo Frame:

```erb
<%= turbo_frame_tag "catches",
      autoscroll: true,
      data: { autoscroll_block: "start" } do %>
```

Adding an `autoscroll` attribute with a value of `true` tells Turbo to automatically scroll the Turbo Frame into view after loading. By default it will scroll to the _end_ of the frame. To instead scroll to the start of the frame, add a `data-autoscroll-block` attribute with a value of `start`.

## Exercise: Fix the No Catches Page

If no catches match the filter criteria, you'll see a sad face with a "Log a catch!" link. And if you click that link—poof!—it disappears. 💭

Why? How would you fix it? 🤔

Hint:

As we saw in the video, the `index.html.erb` template renders the `_no_catches.html.erb` partial if there are no fish catches. And that partial is rendered within a Turbo Frame. So when the "Log a catch!" link is clicked, Turbo expects the response to have a matching Turbo Frame. But the link runs the `index` action of the `TackleBoxItemsController`, and the correponding `index.html.erb` template doesn't render a matching Turbo Frame. So you need to change the link so that it breaks out of the frame.

Answer:

```erb
<%= link_to "Log a catch!", tackle_box_items_path,
        data: { turbo_frame: "_top" } %>
```

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
