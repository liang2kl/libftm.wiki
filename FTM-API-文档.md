## API 调用方法

详尽文档参见 `ftm.h` 与 `types.h`。

### 配置 FTM 请求 - 方法一

#### 创建 `ftm_peer_attr` 数组

1. 包含 `types.h` 头文件

2. 根据所需测量的目标的个数 `n`，调用 `n` 次 `alloc_ftm_peer()` 新建 `n` 个 `ftm_peer_attr` 实例，每个实例对应一个目标的各项参数。

3. 调用 `FTM_PEER_SET_ATTR(attr, attr_name, value)` 宏定义设置每个目标对应的参数。

4. 创建包含上述 `n` 个 `ftm_peer_attr` 实例的数组。

#### 新建 `ftm_config` 实例

调用 `alloc_ftm_config(const char *interface_name, struct ftm_peer_attr **peers, int peer_count)` 创建 `ftm_config` 实例。

### 配置 FTM 请求 - 方法二

程序提供了利用配置文件进行配置的接口，配置文件格式参见 `config.h`。

调用 `config.h` 中定义的 `parse_config_file()` 函数即可返回配置好的 `ftm_config` 指针。

### 实现处理结果的回调函数

可以设置一个用于处理测距结果的回调函数。若不进行设置，则程序默认将接收到的参数输出。

回调函数类型为 `void (*)(struct ftm_results_wrap *, uint64_t, void *)`，其定义参见 `ftm.h`，实现参考 `ftm.c` 中的默认处理函数 `print_ftm_results()`和 `main.c` 中的 `custom_result_handler()`。

### 开启 FTM

1. 包含 `ftm.h` 头文件

2. 按照 `ftm.h` 中说明调用 `ftm()`即可。

## 编译与运行（示例）

> 以下说明不适用于 `main` 分支。对于 `main` 分支，参见 [编译、安装与运行](https://github.com/liang2kl/wifi-ftm/wiki/%E7%BC%96%E8%AF%91%E3%80%81%E5%AE%89%E8%A3%85%E4%B8%8E%E8%BF%90%E8%A1%8C)。

首先进行 [环境配置](https://github.com/liang2kl/wifi-ftm/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)。

若不使用配置文件接口（参见 [demo 分支](https://github.com/liang2kl/wifi-ftm/tree/demo)）：

```
gcc -g main.c ftm.c types.c -I /usr/include/libnl3 -lnl-3 -lnl-genl-3 -o ftm.out
```

```
sudo ./ftm.out
```

若使用配置文件接口（参见 [config-file-demo 分支](https://github.com/liang2kl/wifi-ftm/tree/config-file-demo)）：

```
gcc -g main.c config.c ftm.c types.c -I /usr/include/libnl3 -lnl-3 -lnl-genl-3 -o ftm.out
```

```
sudo ./ftm.out <config_file_path> <interface_name> <attemps>
```

其中 `<config_file_path>` 为配置文件的相对或绝对路径，`<interface_name>` 为网卡接口名称，`<attemps>` 为进行测距的次数。