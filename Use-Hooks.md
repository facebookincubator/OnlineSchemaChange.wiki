## Use Hooks

### When hook is useful

You may want to interact with OSC when it is running. Hook is a good fit for following use cases:

* Triggers a shell script at some point during schema change
* Get more insights about the running OSC
* Execute a piece of Python code or make a remote thrift call to interactive with your internal environment

### How to write a hook

There're some example hooks already implemented under `osc/lib/hook.py`. Basically all hooks should derive from `HookBase` and implement the `_execute` function. The simplest possible hook is `NoopHook`, it's basically a runnable hook but does nothing. 

```
class NoopHook(HookBase):
    def _execute(self, payload):
        # add more stuff here
        log.debug("Noop hook, doing nothing here")
```