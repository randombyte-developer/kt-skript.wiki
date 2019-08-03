Official docs: https://docs.spongepowered.org/stable/en/plugin/economy/index.html

Example scripts:

- [Add money to players](https://github.com/randombyte-developer/kt-skript/blob/master/example-scripts/simple/gold-money.ktskript)
- [Withdraw money from players](https://github.com/randombyte-developer/kt-skript/blob/master/example-scripts/simple/buy-command.ktskript)
- [Working with virtual accounts](https://github.com/randombyte-developer/kt-skript/blob/master/example-scripts/simple/tax.ktskript)

Helpers from KtSkript:
- [`EconomyService` object](https://github.com/randombyte-developer/kt-skript/blob/master/src/main/kotlin/de/randombyte/ktskript/utils/Managers.kt)
- [Accounts](https://github.com/randombyte-developer/kt-skript/blob/master/src/main/kotlin/de/randombyte/ktskript/utils/Economy.kt)
- [BigDecimals](https://github.com/randombyte-developer/kt-skript/blob/master/src/main/kotlin/de/randombyte/ktskript/utils/BigDecimals.kt)

Snippets:

```
val player: Player
val acc1 = player.economyAccount

acc1 += 10.toBigDecimal()
acc1 -= 10.toBigDecimal()
player.sendMessage("${acc1.balance.toInt()} is your balance.".t)

val acc2 = EconomyService.getAccount("some-virtual-account")
acc2 += 10.toBigDecimal()
acc2 -= 10.toBigDecimal()

val amount1 = acc2.balance
val amount2 = amount1 * 20
val amount3 = amount1 - 10.5
val amount4 = amount1 + amount2 / 3.5
```