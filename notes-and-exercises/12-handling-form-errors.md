# Handling Form Errors

## Code Snapshot

A snapshot of where the code stands at the end of the video is in the `12-form-errors` directory of the code bundle.

## Gotcha: Invalid Form Submissions and Turbo Drive

Early in the video, without making any changes, we saw that invalid form submissions rendered the `fish_catches/new` template. And Turbo Drive dutifully replaced the page `body` with the response `body`. Here's where that happens in the `create` action of the `FishCatchesController`:

```ruby
def create
  if @fish_catch.save
    ...
  else
    render :new, status: :unprocessable_entity
  end
end
```

What's with the `status: :unprocessable_entity` part, you ask? It sets the status code to [422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/422). And that's crucial, because without it Turbo Drive won't replace the page `body`. (Go ahead, try not setting the status to see what happens.)

💥 **So here's the rule:** invalid form submissions must return a 422 status code to signal Turbo Drive to replace the page `body`. As such, the generators in Rails 7 now set the `unprocessable_entity` status for you when appropriate.

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
