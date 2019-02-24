An encoder writes the data inside a [Message](https://github.com/hestia-rsps/hestia-server-core/wiki/Network-Messages) into a Packet to be sent over the Network.

An example which writes the players details in the `PlayerLogin` message to a Packet:
```
class PlayerLoginEncoder : MessageEncoder<PlayerLogin>() {

    override fun encode(builder: PacketBuilder, message: PlayerLogin) {
        val (username, entity, client) = message
        builder.apply {
            writeOpcode(0)//The packet id
            writeString(username)
            writeInt(entity)
            writeShort(client)
        }
    }

}
```
> Note as the message is a [Kotlin data class](https://kotlinlang.org/docs/reference/data-classes.html) we can use [destructured declarations](https://kotlinlang.org/docs/reference/multi-declarations.html) to make getting message data easier.
