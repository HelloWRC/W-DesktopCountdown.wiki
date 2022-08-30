您可以通过插件API的`hook`和`unhook`函数进行hook。函数用法请见[此处](https://github.com/HelloWRC/W-DesktopCountdown/wiki/%E6%8F%92%E4%BB%B6%E5%85%A5%E9%97%A8#hook)

## `HookMgr`

在倒计时窗口对象中，效果可以调用`HookMgr`对象`hook_mgr`对倒计时窗口对象进行hook。以下为可用方法：

### `hook`

注入对应的模块，使在执行对应模块的前后执行特定的函数。

方法定义：

```python
def hook(self, source, target: str, hook_type: int, catch_return: bool = False) -> functions.hook.Hook: ...
```

传入参数：

| 名称 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `source` | `function` | **是** | - | 要注入的函数 |
| `target` | `str` | **是** | - | 被注入函数id，详见[此处](https://github.com/HelloWRC/W-DesktopCountdown/wiki/%E5%87%BD%E6%95%B0hook) |
| `hook_type` | `int` | **是** | - | Hook方式（`0`：原函数之前执行，`1`：原函数之后执行，`2`：覆盖原函数）。如果在同一被替换的函数上，被多次以覆盖注入，那么会引发异常。 |
| `catch_return` | `bool` | 否 | `False` | 是否劫持原函数的返回值。如果劫持，原函数的返回值会以最后一个形参传入，并以要注入的函数的返回值作为原函数的返回值 |

返回值：钩子对象（`functions.hook.Hook`）

## `unhook`

将钩子脱钩，还原都注入前的状态。

方法定义：

```python
def unhook(self, content: functions.hook.Hook) -> None: ...
```

传入参数：

| 名称 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `content` | `functions.hook.Hook` | **是** | - | 要脱钩的钩子 |

返回值：无

## hook目标表

WIP
