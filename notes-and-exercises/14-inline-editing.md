# Inline Editing

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `14-inline-editing` directory of the code bundle.

## Visual Cues

First we changed the `_fish_catch` partial so that when the Tackle Box page is initially rendered, each fish catch row is in a unique Turbo Frame. Then we wrapped the `_form` partial in a matching Turbo Frame. So when the "Edit" link is clicked, the fish catch row is replaced by an edit form:

![14-inline-editing-1](images/14-inline-editing-1.jpg)

Then we changed the `update` action to render an `update.turbo_stream.erb` template which renders Turbo Streams to update the stats (using the `_stats` partial) and replace the edit form with the updated fish catch (using the `_fish_catch` partial):

![14-inline-editing-2](images/14-inline-editing-2.jpg)

## Cleaning Up Duplication 🧹

It's hard not to notice that we have some code duplication when it comes to updating the stats. The following three lines are used in the `create.turbo_stream.erb`, `destroy.turbo_stream.erb`, and `update.turbo_stream.erb` templates:

```erb
<%= turbo_stream.update "stats" do %>
  <%= render "tackle_box_items/stats", fish_catches: @fish_catches %>
<% end %>
```

Indeed, in the videos we outright copied the code three times! 😀

When you're trying to learn something new, it helps if there's not a lot of indirection. For that reason, we decided to duplicate the code so you can clearly see what each template does.

But now that you're a pro, how do you clean up this sort of duplication? Well, remember, these are just typical Rails view templates. And an easy way to remove duplication in templates is to define view helpers.

For example, you could define a `render_update_stats_stream` helper method like so:

```ruby
def render_update_stats_stream(fish_catches)
  turbo_stream.update "stats" do
    render "tackle_box_items/stats", fish_catches: fish_catches
  end
end
```

Toss that method in the `FishCatchesHelper` (in `fish_catches_helper.rb`) and then use the helper in `create.turbo_stream.erb`, `destroy.turbo_stream.erb`, and `update.turbo_stream.erb` like so:

```erb
<%= render_update_stats_stream(@fish_catches) %>
```

That not only cleans up the templates, it also gives you a single source of truth for how stats are updated. So yeah, all the traditional Ruby and Rails refactoring techniques apply.

## Supporting JavaScript Disabled

Just to round out these CRUD actions when it comes to supporting different formats, here's an `update` action with a fallback for browsers with JS disabled:

```ruby
def update
  respond_to do |format|
    if @fish_catch.update(fish_catch_params)
      format.turbo_stream do
        @fish_catches = fish_catches_for_bait(@fish_catch.bait)
      end
      format.html do
        redirect_to tackle_box_item_for_catch(@fish_catch)
      end
    else
      format.html { render :edit, status: :unprocessable_entity }
    end
  end
end
```

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
