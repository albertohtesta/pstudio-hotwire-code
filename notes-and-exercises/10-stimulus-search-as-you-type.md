# Stimulus: Search-As-You-Type

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `10-search-baits-stimulus` directory of the code bundle.

## Visual Cue

![10-stimulus](images/10-stimulus.jpg)

## Accessing Events

As we mentioned in the video, the event that triggered a Stimulus action is passed to the action as the first argument. So, in the case of the `submit` action, you could use the `event` to get the `form` element, like so:

```js
submit(event) {
  event.target.form.requestSubmit();
}
```

We figured somebody might ask, so now you know! 🤓

## Registering Controllers

If you manually create a Stimulus controller (without running the generator), you'll need to register it by running:

```bash
./bin/rails stimulus:manifest:update
```

That task updates the `app/javascript/controllers/index.js` file.

## Enabling Stimulus Debug Mode 🐞

When trouble strikes, or when you just want to see what's going on behind the scenes, it's helpful to know that Stimulus has a debug mode. You can enable it during the application initialization phase by adding the following to the `app/javascript/controllers/index.js` file:

```js
application.debug = true
```

Or you can enable it at runtime from the browser's console by using:

```js
window.Stimulus.debug = true
```

Once enabled, you'll see controller lifecycle events and actions logged to the console with contextual information to help you, well, debug.

Go ahead; give it a try!

## Dive Deeper

There's a lot more to Stimulus, and we'll explore more of its capabilities in upcoming modules. For now, you may want to bookmark the official [Stimulus Handbook](https://stimulus.hotwired.dev/handbook/introduction) and [Reference](https://stimulus.hotwired.dev/reference/controllers).

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
