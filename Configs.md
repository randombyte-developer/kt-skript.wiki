Official docs: https://docs.spongepowered.org/stable/en/plugin/configuration/index.html

```
val loader = script.path.parent.resolve("my-config.conf").toConfigurationLoader()
val rootNode = loader.load()
val node1 = rootNode.getNode("test-node")
val value = node1.string

rootNode.getNode("save-test").setValue("TestValue123")

loader.save(rootNode)
```