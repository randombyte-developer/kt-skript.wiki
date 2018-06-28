You can listen to the normal Sponge events like so:

```
registerListener<ClientConnectionEvent.Login> {
  // do stuff
}
```

The [receiver](https://kotlinlang.org/docs/reference/lambdas.html#function-literals-with-receiver) of the function (essentially the `this`) is the [`Event`](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/Event.html) which is listened for.