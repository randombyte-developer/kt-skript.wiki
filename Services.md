Official docs: https://docs.spongepowered.org/stable/en/plugin/services.html

Helpers:

```
if (SomeServiceClass::class.available) {
  val serviceInstance = SomeServiceClass::class.service
  // do stuff
}

```