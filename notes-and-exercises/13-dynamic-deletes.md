# Dynamic Deletes

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `13-dynamic-deletes` directory of the code bundle.

## Visual Cue

We changed the `destroy` action to render a `destroy.turbo_stream.erb` template which updates the stats (using the `_stats` partial) and removes the catch from the list:

![13-dynamic-deletes](images/13-dynamic-deletes.jpg)

## Inline Turbo Stream

If all we needed to do was dynamically remove a fish catch from the list, and not also update the stats, we could render a simple Turbo Stream response inline, like so:

```ruby
def destroy
  @fish_catch.destroy

  render turbo_stream: turbo_stream.remove(@fish_catch)
end
```

Just something to keep in mind when you need a simple, dynamic delete. 👌

## Supporting JavaScript Disabled

You've probably already got the hang of using `respond_to` for falling back when JS is disabled. Just for the sake of symmetry with the `create` action, here's `destroy` responding to both `turbo_stream` and `html` formats:

```ruby
def destroy
  @fish_catch.destroy

  respond_to do |format|
    format.turbo_stream do
      @fish_catches = fish_catches_for_bait(@fish_catch.bait)
    end
    format.html { redirect_to tackle_box_item_for_catch(@fish_catch) }
  end
end
```

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
