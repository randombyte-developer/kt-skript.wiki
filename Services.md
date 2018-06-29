Official docs: https://docs.spongepowered.org/stable/en/plugin/services.html

Helpers (example with EconomyService):

```
if (EconomyService::class.available) {
  val economyService = EconomyService::class.service
  // do stuff
}

```

### Economy

```
val account = player.economyAccount
// do stuff
```

Read more about economy in the [official docs](https://docs.spongepowered.org/stable/en/plugin/economy/index.html).