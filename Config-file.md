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

## matrix.homeserverURL

Put the URL to your homeserver here. (The bot account must be a member of this server)

## matrix.username

Put the username of an already existing matrix account here. The gotify matrix bot will **not** create a new user for you.

## matrix.password

This is the password for the matrix account with the given username and the homeserver.

## matrix.token

Here you can put a auth token for your matrix user. You can get one by using the following command:

```bash
curl -XPOST -d '{"type":"m.login.password", "user":"bot", "password":"mySecretPassword123"}' "https://matrix.myurl.com/_matrix/client/r0/login"
```

If your login credentials are correct you will get a JSON response. Your access token can be found under the `access_token` attribute.

## Why token and password?

Currently, you need password authentication for sending encrypted messages and token authentication for sending unencrypted ones. This will change in the near future. If you want to make sure it will always work, fill in both fields.

## matrix.roomID

Here you can put your unique identifier for the matrix room where the bot should send the messages. There are other ways to get this ID, but I recommend using the WebClient [element](https://app.element.io). You can go to your room, go into the settings, click at advanced. You can find your room ID in the Room information category.

*HINT:* make sure the bot account is a member of this room

## matrix.encrypted

This boolean determines if the bot will send messages with end to end encryption or not.

I would recommend you to set this to true.

## debug

If this boolean is set, the bot will print more logs into the console.

*HINT:* you can view docker logs by typing `docker logs [containername] -f` 