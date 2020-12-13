## API 调用方法
### 配置 FTM 请求

#### 创建 `ftm_peer_attr` 数组

1. 包含 `types.h` 头文件

2. 根据所需测量的目标的个数 `n`，调用 `n` 次 `alloc_ftm_peer()` 新建 `n` 个 `ftm_peer_attr` 实例，每个实例对应一个目标的各项参数。

3. 调用 `FTM_PEER_SET_ATTR(attr, attr_name, value)` 宏定义设置每个目标对应的参数。

   > `attr`：`ftm_peer_attr` 指针
   >
   > `attr_name`： `ftm_peer_attr` 结构内成员名
   >
   > `value`：设置的参数值

4. 创建包含上述 `n` 个 `ftm_peer_attr` 实例的数组。

#### 新建 `ftm_config` 实例

1. Terminal 中输入 `ifconfig` 获取无线网卡接口的名称（如 `wlp3s0`）。

2. 调用 `alloc_ftm_config(const char *interface_name, struct ftm_peer_attr **peers, int peer_count)` 创建 `ftm_config` 实例

   > `interface_name`：第一步中获取的接口名称
   >
   > `peers`：创建的 `ftm_peer_attr` 数组
   >
   > `peer_count`：`ftm_peer_attr` 数组元素的个数，即 `n`

#### 设置处理结果的回调函数

1. 可以设置一个用于处理测距结果的回调函数。若不进行设置，则程序默认将接收到的参数打印。

2. 回调函数类型为 `void (*)(struct ftm_results_wrap *)` 的回调函数，其实现参考 `ftm.c` 中的默认处理函数 `print_ftm_results()`。

### 开启 FTM

1. 包含 `ftm.h` 头文件

2. 调用 `ftm(struct ftm_config *config, void (*handler)(struct ftm_results_wrap *wrap), int attemps)`即可。

   > `config`：上面创建的 `ftm_config` 实例
   > 
   > `handler`：回调函数，可为 `NULL`
   > 
   > `atttemps`：测距次数

## 其他
环境配置：参见[环境配置与编译运行](https://github.com/liang2kl/wifi-ftm/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE%E4%B8%8E%E7%BC%96%E8%AF%91%E8%BF%90%E8%A1%8C)

编译：

```
gcc -g main.c ftm.c types.c -I /usr/include/libnl3 -lnl-3 -lnl-genl-3 -o ftm.out
```

运行：

```
sudo ./ftm.out
```