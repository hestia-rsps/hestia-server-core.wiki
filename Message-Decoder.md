A message decoder reads data from a Packet and passes it into a [Message](https://github.com/hestia-rsps/hestia-server-core/wiki/Network-Messages). 
Message decoder requires an expected packet size and opcode as arguments.

```
class PlayerLoginDecoder : MessageDecoder<PlayerLogin>(Packet.Type.VAR_BYTE, 0) {

    override fun decode(ctx: ChannelHandlerContext, packet: Packet): PlayerLogin? {
        return PlayerLogin(packet.readString(), packet.readInt(), packet.readShort())
    }

}
```