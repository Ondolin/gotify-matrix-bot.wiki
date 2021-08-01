The config file is the place where you can put all your login information for matrix and gotify.

Here you can see how the `config.yaml` files should look like:

```yaml
gotify:
  URL: "https://gotify.myurl.com"
  apiToken: "A gotify client API token"
  pollTime: "*/10 * * * * *"
matrix:
  homeserverURL: "https://matrix.myurl.com"
  username: "bot"
  password: "mySecretPassword123"
  token: "A matrix API token for the given username"
  roomID: " !jThZPNLCkwnhJzBtOY:matrix.myurl.com"
  encrypted: true
debug: false
```

## General information

All values within the config (except booleans) should be strings (surrounded by quotation marks). For booleans just write `true` or `false`

## gotify.URL

This URL should point to your gotify server.

## gotify.apiToken

Generate an API token in the web interface of gotify. Make sure it is a client token.

## gotify.pollTime

Take a look at how cron jobs works [here](https://en.wikipedia.org/wiki/Cron).

### Examples

Run once a minute: "0 * * * * *"

Run every 10 seconds "*/10 * * * * *"