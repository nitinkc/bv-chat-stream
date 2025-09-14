# Repository Scaffold – bv-chat-stream

```
bv-chat-stream/
  README.md
  ARCHITECTURE.md
  pom.xml
  docs/
    adr/ (symlink or copy of shared relevant ADRs)
    events/
      chat.message.sent.v1.json
  services/
    chat-service/
      src/main/java/...
      bdd/features/send_message.feature
    presence-service/
      proto/presence.proto
      bdd/features/presence_updates.feature
    attachment-service/
      src/main/java/...
  infra/
    pulumi/
  test-support/
    docker-compose.chat.yml
  contracts/
    websocket/
    grpc/
  performance/
    gatling/ChatFanoutSimulation.scala
  .github/workflows/ci.yml
  config/
    application-local.yaml
```

## Key Points
| Aspect | Choice |
|--------|--------|
| Message durability | Kafka (partition by roomId) |
| Presence | Redis TTL keys |
| Cross-region replication | MirrorMaker (later) |
| Security | JWT on WS handshake, periodic revalidate |
| Backpressure | Per-session outbound queue cap |
