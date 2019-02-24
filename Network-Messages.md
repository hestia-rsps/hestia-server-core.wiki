Network messages are containers for transferring data, messages are decoded using MessageDecoder from inbound packets and encoded using MessageEncoder to outbound packets.

An example implementation of a message:

```
/**
 * Notification to the social-server that a player has logged into the game server
 * @param name The players display name
 * @param entity The players entity id
 * @param client The players client index
 */
data class PlayerLogin(val name: String, val entity: Int, val client: Int): Message
```

> It is recommended to use [Kotlin data classes](https://kotlinlang.org/docs/reference/data-classes.html) to make [encoding](https://github.com/hestia-rsps/hestia-server-core/wiki/Message-Encoder) easier.