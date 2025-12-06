# Turbo Stream Format: Deep Dive

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `08-stream-format` directory of the code bundle.

## Inlined Turbo Stream Rendering

You probably already guessed this, but here's what the `respond_to` block of the `create` action would look like if you rendered a turbo stream response inline:

```ruby
respond_to do |format|
  format.turbo_stream do
    render turbo_stream: turbo_stream.replace(@bait, @bait)
  end
  format.html { redirect_to baits_url }
end
```

## Disabling Turbo

In the video, we disabled JavaScript in the browser to see how the application would respond without Turbo enabled. Another way to do that is to, well, explicitly disable Turbo.

And you've already seen how to do that. Simply add the following line back into the `application.js` file:

```js
Turbo.session.drive = false
```

You just gotta remember to remove that line later. 😉

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
