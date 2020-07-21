You can listen to the normal Sponge events like so:

```
registerListener<ClientConnectionEvent.Login> {
  // do stuff
}
```

The [receiver](https://kotlinlang.org/docs/reference/lambdas.html#function-literals-with-receiver) of the function (essentially the `this`) is the [`Event`](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/Event.html) which is listened for. So in this example you can call:

```
registerListener<ClientConnectionEvent.Login> {
  this.getConnection()
  getConnection()
  connection
}
```

All these point to the exact same [function](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/network/ClientConnectionEvent.Login.html#getConnection--).

To make things easier, some events were directly named, so you can write:

```
onPlayerLogin {
  // do stuff
}
```

You can see all the available short named events in the [events.kt](https://github.com/randombyte-developer/kt-skript/blob/master/src/main/kotlin/de/randombyte/ktskript/utils/events/Events.kt).

## Forge events

Here is a helper library script to register Forge events: https://github.com/randombyte-developer/kt-skript/tree/master/lib-scripts/forge-events

## Pixelmon events

Here is a helper library script to register Pixelmon events: https://github.com/randombyte-developer/kt-skript/tree/master/lib-scripts/pixelmon-events
Thanks [@alexantoniades](https://github.com/alexantoniades)