Network messages are containers for transferring data, messages are decoded using MessageDecoder from inbound packets and encoded using MessageEncoder to outbound packets.

Messages are normally [Kotlin data classes](https://kotlinlang.org/docs/reference/data-classes.html)

SocialDetails; an example implementation of a message

```
/**
 * Notification that the world is now registered on the world-server
 * @param world The allocated world id
 */
data class SocialDetails(val world: Int): Message
```