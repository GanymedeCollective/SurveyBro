# survey-bro

Exposes a single command `/poll` that prompts for info to model a poll. Answers are either pointing to `Yes` or `No`. Users picking `Yes` answers get assigned a custom role upon the poll closing.

## Discord setup

1. Create an application in the [Discord developer portal](https://discord.com/developers/applications) and copy its bot token. No privileged intents are needed.
2. Invite the bot with the `bot` and `applications.commands` scopes and these permissions: Manage Roles, View Channels, Send Messages, Read Message History:

   ```
   https://discord.com/oauth2/authorize?client_id=<APPLICATION_ID>&scope=bot+applications.commands&permissions=268504064
   ```

`/poll` is available in servers to members with Manage Roles; server admins can change that under Server Settings → Integrations.

## Running with Docker

The bot needs a MongoDB instance to store open polls.

### Docker Compose (bot + MongoDB)

Set `DISCORD_TOKEN` (and `TZ` if needed) in `docker-compose.yaml`, then:

```sh
docker compose up -d --build
docker compose logs -f bot   # "<name> ready, /poll registered" once connected
```

Polls are kept in the `survey-bro-data` volume, so open polls survive restarts and close on time afterwards.

### Image only

```sh
docker build -t survey-bro .
docker run -d --name survey-bro --restart unless-stopped \
  -e DISCORD_TOKEN=... \
  -e MONGODB_URI=mongodb://mongo-host:27017 \
  -e TZ=Europe/Paris \
  survey-bro
```

The bot stops cleanly on `SIGTERM` (`docker stop`); polls interrupted mid-close are resumed on the next start.

## Environment variables

| Variable        | Required | Description                                                                                                                                 |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `DISCORD_TOKEN` | yes      | Bot token from the developer portal.                                                                                                        |
| `MONGODB_URI`   | yes      | MongoDB connection string, e.g. `mongodb://mongo:27017`. Polls are stored in the `polls` collection of the `survey_bro` database.           |
| `TZ`            | no       | IANA time zone (e.g. `Europe/Paris`) used to read dates typed in the poll form: `16/12` closes at the end of that day in this zone. Defaults to UTC. |
