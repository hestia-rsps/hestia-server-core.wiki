Network messages are containers for transferring data, messages are decoded using MessageDecoder from inbound packets and encoded using MessageEncoder to outbound packets.

Messages are normally [Kotlin data classes](https://kotlinlang.org/docs/reference/data-classes.html)

An example of a message which sends the allocated world id from the social-server to the game-server:

`data class SocialDetails(val world: Int): Message`