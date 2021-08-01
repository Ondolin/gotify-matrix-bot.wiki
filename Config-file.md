The config file is the place where you can put all your login information for matrix and gotify.

Here you can see how the `config.yaml` files should look like:

```yaml
gotify:
  URL: "gotify.myurl.com"
  apiToken: "A gotify client API token"
  pollTime: "*/10 * * * * *"
matrix:
  homeserverURL: "matrix.myurl.com"
  username: "bot"
  password: "mySecretPassword123"
  token: "A matrix API token for the given username"
  roomID: " !jThZPNLCkwnhJzBtOY:matrix.myurl.com"
  encrypted: true
debug: false
```