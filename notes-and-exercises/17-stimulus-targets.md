# Stimulus Targets

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `17-stimulus-targets` directory of the code bundle.

## Visual Cue

![17-stimulus-targets](images/17-stimulus-targets.jpg)

## Custom Turbo Events

In addition to the `turbo:click` event, Turbo automatically emits [other custom events](https://turbo.hotwired.dev/reference/events) at various points in the navigation lifecycle. You might want to experiment with some of these events to see when they're emitted. To do that, in the `application.js` file you can add event listeners that log the event to the console, like so:

```js
window.addEventListener("turbo:frame-render", (e) => {
  console.log("turbo:frame-render", e)
})

window.addEventListener("turbo:frame-load", (e) => {
  console.log("turbo:frame-load", e)
})
```

## Dive Deeper

We'll look at another example of Stimulus targets in the next module. In the meantime, you might want to glance through the [Targets Reference](https://stimulus.hotwired.dev/reference/targets).

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
