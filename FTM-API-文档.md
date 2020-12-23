## API 调用方法

详尽文档参见 `initiator_xx.h`。

### 配置 FTM 请求 - 方法一

#### 创建 `ftm_peer_attr` 数组

1. 根据所需测量的目标的个数 `n`，调用 `n` 次 `alloc_ftm_peer()` 新建 `n` 个 `ftm_peer_attr` 实例，每个实例对应一个目标的各项参数。

2. 调用 `FTM_PEER_SET_ATTR(attr, attr_name, value)` 宏定义设置每个目标对应的参数（MAC 地址使用 `FTM_PEER_SET_ATTR_ADDR(attr, addr)` 设置）。

3. 创建包含上述 `n` 个 `ftm_peer_attr` 实例的数组。

#### 新建 `ftm_config` 实例

调用 `alloc_ftm_config(const char *interface_name, struct ftm_peer_attr **peers, int peer_count)` 创建 `ftm_config` 实例。

### 配置 FTM 请求 - 方法二

程序提供了利用配置文件进行配置的接口，自动完成 `方法一` 中的配置过程。配置文件格式参见 `config.h`。

调用 `config.h` 中定义的 `parse_config_file()` 函数即可返回配置好的 `ftm_config` 指针。

### 实现处理结果的回调函数

可以设置一个用于处理测距结果的回调函数。若不进行设置，则程序默认将接收到的参数输出。

回调函数类型为 `void (*)(struct ftm_results_wrap *, uint, uint, void *)`，其定义参见 `initiator_start.h`，实现参考 `initiator_start.c` 中的默认处理函数 `print_ftm_results()`和 `initiator.c` 中的 `custom_result_handler()`。

### 开启 FTM

按照 `initiator_start.h` 中说明调用 `ftm()`即可。

## 编译与运行

作为 initator，编译需要链接的文件：`main.c`、`initiator.c`、所有 `initiator_xx.c`、`nl.c`。

编译的其他参数：`-I /usr/include/libnl3 -lnl-3 -lnl-genl-3`

运行需要超级用户权限。