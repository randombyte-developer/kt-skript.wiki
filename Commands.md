Sources: https://github.com/randombyte-developer/kt-skript/tree/master/src/main/kotlin/de/randombyte/ktskript/utils/commands

Execute commands:

```
player.executeCommand("/warp spawn")
Server.console.executeCommand("/say What a wonderful day!")
Server.onlinePlayers.executeCommand("/warp event")
```

Create new commands:

Official docs: https://docs.spongepowered.org/stable/en/plugin/commands/index.html
Source: [`CommandSpec` helpers](https://github.com/randombyte-developer/kt-skript/blob/master/src/main/kotlin/de/randombyte/ktskript/utils/commands/commands.kt) and [`CommandElement` helpers](https://github.com/randombyte-developer/kt-skript/blob/master/src/main/kotlin/de/randombyte/ktskript/utils/commands/commandElements.kt)

```
registerCommand("")
```