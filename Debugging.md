A large number of pipeline and related classes have a Simple implementation and a Debug variant which can be used to see exactly what data is being processed throughout the networking process.

| Class | Debug |
| ---- | ---- |
| **Codec** |
| MessageDispatcher | DebugMessageDispatcher |
| **Pipeline** |
| SimplePacketDecoder | DebugPacketDecoder |
| SimpleMessageDecoder | DebugMessageDecoder |
| SimpleMessageHandler | DebugMessageHandler |
| SimpleMessageEncoder | DebugMessageEncoder |
| **Handshake** |
| SimplePacketHandshakeDecoder | DebugPacketHandshakeDecoder |
| SimpleMessageHandshake | DebugMessageHandshake |
| SimpleMessageHandshakeDecoder | DebugMessageHandshakeDecoder |
| SimpleMessageHandshakeDispatcher | DebugMessageHandshakeDispatcher |