# Stimulus Values

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `18-stimulus-values` directory of the code bundle.

## Visual Cue

![18-stimulus-values](images/18-stimulus-values.jpg)

## Default Stimulus Values

It's worth noting that you can set default values which are used in the event that values aren't passed to the controller. For example:

```js
static values = {
  min: {
    type: Number,
    default: 1
  },
  max: {
    type: Number,
    default: 10
  },
}
```

## Back Button Issue

When you navigate to the [Catches](http://localhost:3000/fish_catches) page, the `connect` function of `range_slider_controller.js` transforms the page by adding a slider element to the `sliderTarget`:

```js
this.slider = noUiSlider.create(this.sliderTarget, {
  ...
})
```

If you then change the filter form, Turbo Drive updates the URL and saves a copy of the transformed page to its cache. Now if you press the Back button, Turbo Drive restores the page from the cache, fires `connect` again, and a second slider element is added to the `sliderTarget`. 😓

To avoid this problem, in `connect` you can remove the slider element if it already exists on the page, like so:

```js
connect() {
  const existingSlider = this.sliderTarget.firstElementChild;
  if (existingSlider) {
    existingSlider.remove();
  }

  // existing code
}
```

For more details on this issue, see [Making Transformations Idempotent](https://turbo.hotwired.dev/handbook/building#making-transformations-idempotent).

## Dive Deeper

For more details on using Stimulus values, glance through the [Values Reference](https://stimulus.hotwired.dev/reference/values).

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
