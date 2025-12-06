# Containerizing with Docker

If you'd like to run the `fishing` app in a Docker container for a standardized operating environment, Mark Brooks was kind enough to share the files you'll need.

Here's the `Dockerfile`:

```dockerfile
FROM ruby:3.1.0
RUN curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -
RUN echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list
RUN apt update -qq
RUN apt install -y build-essential yarn
WORKDIR /app
COPY . .
RUN bundle install
RUN yarn install
RUN gem install foreman
EXPOSE 3000
CMD ["bundle","exec","rails","server","-b","0.0.0.0","-p","3000”]
```

And here's the `docker-compose.yml`:

```yaml
version: "3.9"
services:
  app:
    build:
      context: .
    command: bash -c "rm -f tmp/pids/server.pid && ./bin/dev"
    tty: true
    container_name: fishing
    volumes:
      - .:/app:cached
    environment:
      - RAILS_ENV=${RAILS_ENV:-development}
    ports:
      - "3000:3000"
```

One gotcha: Mark figured out that the `tty: true` line must be included because the `--watch` option used in `bin/dev` exits when `stdin` is closed. For more background on why this is necessary, see this [GitHub issue](https://github.com/rails/rails/issues/44048).

Finally, because the Docker container is effectively a remote instance, `Procfile.dev` needs to be modified to bind the server to `0.0.0.0` in order to accept connections from anywhere:

```procfile
web: bin/rails server -p 3000 -b '0.0.0.0'
js: yarn build --watch
css: yarn build:css --watch
```

You see that same pattern in the `CMD` section of the `Dockerfile` and also in the `docker-compose.yml`.

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
