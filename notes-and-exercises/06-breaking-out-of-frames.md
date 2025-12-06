# Breaking Out of Frames

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `06-frame-breakout` directory of the code bundle.

## Data Attribute Disco 🕺

If you're new to setting data attributes using Rails view helpers, it may have felt like we showed off some funky dance moves.

To set the `data-turbo-frame` attribute on the link, we used the `data` option of the `link_to` helper, like this:

```erb
<%= link_to bait.name, bait, data: { turbo_frame: "_top" } %>
```

Notice we're using a Ruby symbol and an underscore (`turbo_frame`), and yet the generated HTML has the correct `data-turbo-frame` attribute:

```html
<a href="/baits/4" data-turbo-frame="_top">Mr. Mustache</a>
```

The exact same HTML is generated if we use a string with a hyphen (`"turbo-frame"`), like so:

```ruby
<%= link_to bait.name, bait, data: {"turbo-frame": "_top"} %>
```

This more closely mirrors what gets generated, but we have to mess with those pesky quotes because symbols can't include hyphens. So our preference is to use a symbol rather than a string and let the helper sort it out.

Oh, and Mr. Mustache on the disco dance floor?! Let's not go there.

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
