Silly提供了一个**patch**模块来为热修复做了一定的支持。

该模块只支持以模块为单位进行修复，原型如下：
```Lua
        patch(new_env, run_module, new_module)
```
通过该函数，我们可以将`new_module`中的状态重置到，当前`run_module`的当前的运行状态。

这里的运行状态是指，`new_module`中所有`导出函数`用到的所有上值(包括上值函数)。 即`new_module`中所有函数及上值函数所用到的一切变量, 均取自`run_module`的当前状态。

当调用完patch函数之后, `run_module`中所有函数将被替换为"`new_module`"中的新函数，例如：

```Lua
        local env = {}
        local runm = require "module"
        local newm = assert(loadfile(fixfile, "bt", env))()
        patch(env, runm, newm)
```

在[console模块](https://github.com/findstr/silly/blob/dev/lualib/console.lua)中提供了一个patch命令，可以方便的对某个模块进行修复替换。

-----------------------------------

使用**Patch**有几个要注意的地方。

- 这个模块设计之初只用于修复一些模块的局部性bug, 如果想使用此模块来进行功能热更新，需要三思而行。
- 为了解决定时器自动适配功能, **Patch**会将`run_module`中的导出函数的所有上值替换为`new_module`中的导出函数的上值. 因此**不得改变原有函数的参数及返回值含义**。下面代码可以在下次定时器触发时，无缝切换为新的`timer_foo`函数.
```Lua
	local M1 = load([[
	local core = require "sys.core"
	local M = {}
	local foo
	local timer_foo
	function timer_foo()
		foo = "hello"
		print("timer old")
		core.timeout(100, timer_foo)
	end
	function M.timer_foo()
		timer_foo()
		foo = "bar"
	end
	function M.get_foo()
		return foo
	end
	return M
	]], nil, "t", _ENV)()

	local ENV = setmetatable({}, {__index = _ENV})
	local M2 = load([[
	local core = require "sys.core"
	local M = {}
	local foo
	local timer_foo
	function timer_foo()
		foo = "world"
		print("timer new")
		if timer_foo then
			core.timeout(500, timer_foo)
		end
	end
	function M.timer_foo()
		timer_foo()
		foo = "bar"
	end
	function M.get_foo()
		return foo
	end
	function M.stop()
		timer_foo = nil
	end
	return M
	]], nil, "t", ENV)()
	patch(ENV, M1, M2)
```
- 此模块在将“修复函数”重置为运行时状态时，依赖于上值的名字，因此在写修复代码时必须要注意:**不得改变已有变量名的含义**。例如下面代码就不可以用来热修复。在这种情况下，fix code是不可能被重置到run code当时的运行时状态，因为上值foo的含义已经改变了。这种情况下就会引发一些诡异bug.
```Lua
        --run code
        local M = {}
        local foo = "foo"
        function M.bar()
                return foo .. "hello"
        end
        return M
        --fix code
        local M = {}
        local foo1 = "foo"
        local foo = "hello"
        function M.bar()
                return foo1 .. foo
        end
        return M
```
- **Patch**在修复函数时，对于`内部函数`的修复，其实是依赖于`导出函数`的上值来进行。如果一个`内部函数`没有被任何`导出函数`引用，那么就无法通过**Patch**来进行修复。同时需注意**如果在chunk代码中直接添加定时器，那么这个定时器是无法被修复的，而且在进行修复时会产生两份定时器同时运行**。如下面代码，在进行修复时timer_foo不仅无法被修复，还会有一份**新的**timer_foo同时在运行。
```Lua
        local core = require "sys.core"
        local M = {}
        local timer_foo
        function timer_foo()
                --do something
                core.timeout(1000, timer_foo)
        end
        function M.bar()
                --do something
        end
        return M
```
