# 1. 引言
1. C 语言有变参函数，例如 `printf`
2. C++11 引入了变参模板 (variadic template)

相应的，在 C 预处理器中，其实也很早就支持“变参宏”了，例如：
```c++
#define MY_LOG(level, fmt, ...) \
  if (level > g_level) printf(fmt, ##__VA_ARGS__)
```

# 2. 问题
## 2.1. 参数变换
前述的 `MY_LOG` 只是简单地把自己的参数**原封不动地**“转发”给 `printf`，那么，我们能否对参数做一些变换，再转发给 printf 呢？例如，对于 `std::string`，我们转发它的 `.c_str()`。

```c++
#define SMART_printf(fmt,...) some impl ...
```
我们期望：
```c++
std::string dbname = ...;
Status status = DB::Open(dbname, ...);
if (!status.ok())
  SMART_printf("DB::Open(%s) fail with status code = %d, msg = %s\n",
               dbname, status.code(), status.ToString());
```
其中 `SMART_printf` 可以等效于：
```c++
printf("DB::Open(%s) fail with status code = %d, msg = %s\n",
       dbname.c_str(), status.code(), status.ToString().c_str());
```
## 2.2. 默认参数
例如系统调用 `open`:
```c++
int open(const char *pathname, int flags);
int open(const char *pathname, int flags, mode_t mode);
```
其实它的函数原型是:
```c++
int open(const char *pathname, int flags, ...);
```
`mode` 参数只有在创建文件时才有用，往往有人在创建文件时忘记传入第三个参数而导致文件 mode 成为一个莫名其妙的值（UB : undefined behavior）。

那么，我们能否在 C 语言的能力范围内，定义一个宏 `SafeOpen` 转调 `open`，即便传两个参数时，也不会 UB ？
## 2.3. 超级能力
例如 [[Enum Reflection]]，将宏的参数使用多次，并且每次都展开为不同的形式。

# 3. 解决方案
第一步，我们得知道，preproc 的能力边界在哪里，一切都必须在这个能力边界内运转。

TODO:
