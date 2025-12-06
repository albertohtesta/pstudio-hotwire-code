# Forms and Lists

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `11-forms-and-lists` directory of the code bundle.

## Visual Cues

Before applying any Hotwire to the Tackle Box page, all interactions end up rendering the `show` template with its 3 partials:

![11-forms-lists-1](images/11-forms-lists-1.jpg)

We changed the `create` action to render a `create.turbo_stream.erb` template which uses the same 3 partials to update affected parts of the page when a catch is logged:

![11-forms-lists-2](images/11-forms-lists-2.jpg)

## Rendering a Turbo Stream Without a Block

In the video, we rendered the Turbo Stream to update the stats using a block, like so:

```erb
<%= turbo_stream.update "stats" do %>
  <%= render "tackle_box_items/stats", fish_catches: @fish_catches %>
<% end %>
```

This updates the target in the DOM with the content in the block.

As we mentioned, instead of using a block you can pass a full set of rendering options as keyword arguments, like this:

```erb
<%= turbo_stream.update "stats",
        partial: "tackle_box_items/stats",
        locals: { fish_catches: @fish_catches } %>
```

In this case, the `partial` and `locals` keyword arguments are sponged up and passed along to the standard `render` method.

Similarly, here's how to render the Turbo Stream to update the new catch form using rendering keywords rather than a block:

```erb
<%= turbo_stream.update "new_catch",
      partial: "form",
      locals: { fish_catch: @new_catch } %>
```

We lean toward using the block form in cases where it's more concise.

## Partial Naming Conventions

In the video, we rendered a Turbo Stream that prepends a catch like so:

```erb
<%= turbo_stream.prepend "catches", @fish_catch %>
```

This is short-hand for doing it the long way:

```erb
<%= turbo_stream.prepend "catches",
      partial: "fish_catches/fish_catch",
      locals: { fish_catch: @fish_catch } %>
```

The short way is, well, shorter. And we always try to use it by default. But sometimes the naming conventions don't line up nicely. For example, when the record name doesn't match the partial name. Or the partial is in a non-conventional directory. That's when it's nice to know how to do it the long way.

And yes, if you're wondering, you could also use a block with the short-hand way:

```erb
<%= turbo_stream.prepend "catches" do %>
  <%= render @fish_catch %>
<% end %>
```

Or even use a block with the long-hand way:

```erb
<%= turbo_stream.prepend "catches" do %>
  <%= render partial: "fish_catches/fish_catch",
             locals: { fish_catch: @fish_catch } %>
<% end %>
```

Anyway, we wanted you to know there are multiple ways and no particular way is the right way or the wrong way, they're just different ways. 🤪

## Don't Sweat Shipping Extra HTML 😥

When decomposing pages into Turbo Frames, it's often the case that you end up shipping slighly more HTML down the wire than is needed. In general, don't sweat it. The latency of the talking to the server far outweighs the cost of sending a bit more HTML.

## Supporting JavaScript Disabled

If supporting browsers with JavaScript disabled is important, then the `FishCatchesController#create` action needs to be explicit about how to respond depending on the acceptable response format. If JS is disabled, the `format` will be `html`. Whereas when JS is enabled, the `format` will be `turbo_stream`.

Using `respond_to`, you can handle both formats:

```ruby
def create
  @fish_catch = current_user.fish_catches.new(fish_catch_params)

  respond_to do |format|
    if @fish_catch.save
      format.turbo_stream do
        @fish_catches = fish_catches_for_bait(@fish_catch.bait)
        @new_catch = current_user.fish_catches.new(bait: @fish_catch.bait)
      end
      format.html { redirect_to tackle_box_item_for_catch(@fish_catch) }
    else
      format.html { render :new, status: :unprocessable_entity }
    end
  end
end
```

If the `format` is `turbo_stream`, then by default the `create.turbo_stream.erb` template is rendered and the page is dynamically updated. Otherwise, if the `format` is `html`, then we fall back to redirecting to the `show` action of the `TackleBoxItemsController` which re-renders the entire page.

And remember, if you don't have `format.turbo_stream` and the format is `turbo_stream`, then it will match `format.html` because `html` is a more general response format. So in the case where saving the record fails and the format is `turbo_stream`, the `format.html` will still match.

More on handling form errors coming up next!

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
