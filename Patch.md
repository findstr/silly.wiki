Silly提供了一个**patch**模块来为热修复做了一定的支持。

该模块只提供了一个函数，原型如下：

        patch(fixenv, ...)

通过该函数，我们可以将“修复函数”中的状态重置到，当前“运行函数”的当前的运行状态。

这里的运行状态是指，“修复函数”用到的所有上值。即“修复函数”所用的一切变量（包括上值为函数时用到的变量）均取自“运行函数”状态。

当调用完patch函数之后，需要手动将引用旧函数的地方替换为新函数，例如：

        local env = {}
        local runm = require "module"
        local fixm = assert(loadfile(fixfile, "bt", env))()
        patch(env, fixm["funcname"], run["funcname"])
        runm["funcname"] = fixm["funcname"]

这样就可以将module模块中的funcname函数运行时更新为修复后的代码。

在[console模块](https://github.com/findstr/silly/blob/dev/lualib/console.lua)中提供了一个patch命令，可以方便的对某个模块的某几个模块进行修复替换。

-----------------------------------

使用此模块有几个要注意的地方。

- 这个模块设计之初只用于修复一些模块的局部性bug, 如果想使用此模块来进行功能热更新，需要三思而后行
- 此模块在将“修复函数”重置为运行时状态时，依赖于上值的名字，因此在写修复代码时必须要注意不得改变已有变量名的含义，例如下面代码就不可以用来热修复。在这种情况下，fix code是不可能被重置到run code当时的运行时状态，因为上值foo的含义已经改变了。这种情况下就会引发一些诡异bug.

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

- 如果我们要修复的函数是某个函数的内部函数，对外是不导出的，就必须依赖于他是某个导出函数的上值来更新。比如下面代码中，如果想要修复func1的bug,就必须通过同时更新foo和bar来实现。因为在一个通用的热修复模块中是访问不到func1函数的，只有通过更新foo或bar函数来间接更新func1来完成。但是这里有一个需要注意的是，如果要这么做就必须更新所有使用func1的导出函数（即foo和bar）。姑且将修复前的func1称为func1_run,将修复后的func1称为func1_fix。如果单独更新foo函数，那么foo函数被更新后使用的func1实际上为func1_fix,但是这时侯bar函数由于并没有参于更新，因此他使用的函数还是func1_run函数，在这种情况下，bug可能会出现的更为诡异。

        local M = {}
        local id = 1
        local function func1()
                id = id + 1
                return id
        end
        function M.foo()
                return func1()
        end
        function M.bar()
                return func1()
        end
        return M

