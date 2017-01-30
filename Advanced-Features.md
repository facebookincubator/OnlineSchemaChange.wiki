
## Pro Tips
* If you're running schema change for MyRocks tables, `--fast-index-recreation` is recommended

## Use OnlineSchemaChange as a Python Class

The main logic of OSC is totally separate from CLI, which means you can deeply integrate this logic into your infrastructure if you have your own scheduling system or something like that.