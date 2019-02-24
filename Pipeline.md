A network pipeline handles inbound and outbound network data

Most networks will be split into 5 stages:
```
Byte data -> Packet
Packet -> Message
- Handling Messages (reading messages coming in, creating messages to go out)
Message -> Packet
Packet -> Byte data
```

## Simple pipeline
```
        //Encoder & decoders
        val codec: Codec
        val dispatcher: Dispatcher

        //Channel pipeline
        val pipeline = Pipeline {
            it.addLast(SimplePacketDecoder(codec))//Decodes bytes into packets
        }

        pipeline.apply {
            add(SimpleMessageDecoder(codec))//Decodes packets into messages
          
            add(SimpleMessageHandler(dispatcher))//Sends messages to correct MessageHandlers
            
            add(SimpleMessageEncoder(codec))//Encodes messages into packets and packets into data
        }
```