## 相关资料

1. `nl80211.h` 中所有相关参数：[nl80211整理](https://github.com/liang2kl/wifi_ftm/wiki/nl80211.h%E6%95%B4%E7%90%86)
2. 相关参数的层级关系（完善中）：[Attribute 层级关系](https://github.com/liang2kl/wifi_ftm/wiki/Attribute-%E5%B1%82%E7%BA%A7%E5%85%B3%E7%B3%BB)

## 初始化 Socket

> Each socket defines an independent context for sending and receiving of messages. An application may make use multiple sockets, e.g. a socket to send requests and receive the replies and another socket subscribed to a multicast group to receive notifications.

首先声明一个结构 `nl80211_state`：

```C
#include <netlink/socket.h>

struct nl80211_state {
    struct nl_sock *nl_sock;
    int nl80211_id;
};
```

其中 `nl_sock` 是用于与内核进行通信的 socket，`nl80211_id` 是 nl80211 模块对应的 identifier，将来发送和接收信息时需要此 identifier（需要获取，见下）。

第一步，我们新建一个 `nl80211_state` 实例，并使用 `nl_socket_alloc()` 新建一个 socket：

```C
struct nl80211_state state;
...
state.nl_sock = nl_socket_alloc();
```

> 需要判断 `state->nl_sock` 是否新建成功（指针是否为空）

第二步，我们调用 `genl_connect()` 建立连接：

```C
genl_connect(state->nl_sock);
```

> 返回值不为0，则连接失败

第三步，调用 `nl_socket_set_buffer_size()` 设置 socket 的缓冲空间：

```C
nl_socket_set_buffer_size(state->nl_sock, 8192, 8192);
```

> 8192为iw中设置的值，我们在这里暂且沿用。

至此，socket 初始化完成。

第四步，调用 `genl_ctrl_resolve()` （需要包含 `netlink/genl/ctrl.h` ）获取 nl80211 对应的 identifier：

```C
state.nl80211_id = genl_ctrl_resolve(state->nl_sock, "nl80211");
```

> 如果id < 0，则不存在查询的模块



## 配置并启动 FTM 测距

### 配置 Netlink Message

#### 初始化 Netlink Message

> A netlink protocol is typically based on messages and consists of the netlink message header (`struct nlmsghdr`) plus the payload attached to it.

FTM 的配置与结果接收均通过 Netlink Message 进行。我们先准备启动 FTM 配置的 message 的配置。

首先，使用 `nlmsg_alloc` 初始化一个 `nl_msg` 实例：

```C
#include <netlink/msg.h>

struct nl_msg *msg = nlmsg_alloc();
```

> 需要判断 `msg` 是否新建成功（指针是否为空）

#### 向 Netlink Message 中添加 Header

调用 `genlmsg_put()` 向 message 中添加 header：

```C
genlmsg_put(msg, 0, NL_AUTO_SEQ, state.nl80211_id, 0, 0, NL80211_CMD_PEER_MEASUREMENT_START, 0);
```

> 函数原型：
>
> ```C
> void *genlmsg_put(struct nl_msg *msg, uint32_t port, uint32_t seq, int family,
> 		          int hdrlen, int flags, uint8_t cmd, uint8_t version);
> ```
>

其中，`msg` 为之前创建的 netlink message 的指针；`port` 为 netlink 地址，设置为 `0` 表示与内核通信；`seq` 为某一 request 的序号，用于与 reply 对应，在这里使用`NL_AUTO_SEQ` 自动设置即可；`family` 为之前获取的 nl80211 的 identifier（`state->nl80211_id`)，`cmd` 为 `nl80211.h` 中 `enum nl80211_commands` 所规定的命令（需要 include `nl80211.h`）。在这里我们使用 `NL80211_CMD_PEER_MEASUREMENT_START` 来启动 FTM 测距。

#### 配置相关参数

根据 `nl80211.h`，在执行 `NL80211_CMD_PEER_MEASUREMENT_START` 前，我们需要配置测量相关的参数（`NL80211_ATTR_PEER_MEASUREMENTS`，其子参数在 `enum nl80211_peer_measurement_attrs` 中），同时可选择配置 `NL80211_ATTR_MAC`、`NL80211_ATTR_MAC_MASK` 和 `NL80211_ATTR_TIMEOUT`。

##### 配置方法

配置具有层级关系的 attribute 方法如下：

1. 进入需要设置的参数所在的层级

   >  若所需设置的参数在`enum nl80211_commands`中，则其为最高层级，跳过此步骤。

   下面以 `nl80211_peer_measurement_peer_attrs` 中的 `NL80211_PMSR_ATTR_MAX_PEERS` 为例：

   首先，寻找参数所在位置。根据 `nl80211.h`，有如下层级关系：

   ```C
   enum nl80211_commands
   - NL80211_ATTR_PEER_MEASUREMENTS (enum nl80211_peer_measurement_attrs)
   	- NL80211_PMSR_ATTR_MAX_PEERS
   ```

   我们首先进入 `NL80211_ATTR_PEER_MEASUREMENTS` 所在层级。调用 `nla_nest_start()` 进入下一级：

   ```C
   struct *nlattr pmsr = nla_nest_start(msg, NL80211_ATTR_PEER_MEASUREMENTS);
   ```

   此时，我们已经可以直接设置对应的参数了。若层级更深，则继续调用 `nla_nest_start()`。

   > 注意需用变量保存 `nla_nest_start()` 返回的指针，否则稍后无法返回上一层级。
   >
   > 需要判断指针是否为空。

2. 设置参数

   调用 `nla_put_<data_type>()` 设置相应的参数。查询  `nl80211.h`：

   > @NL80211_PMSR_ATTR_MAX_PEERS: u32 attribute used for capability advertisement only, indicates the maximum number of peers measurements can be done with in a single request.
   >
   > （虽然本参数不可设置，但不妨以此为例）

   我们可以知道 `NL80211_PMSR_ATTR_MAX_PEERS ` 的类型为 u32，因此我们这样设置此参数（假定设置为4）：

   ```C
   nla_put_u32(msg, NL80211_PMSR_ATTR_MAX_PEERS, sizeof(uint32_t), 4);
   ```

   也可以使用 libnl 中的宏定义 `NLA_PUT_U32`：

   ```C
   NLA_PUT_U32(msg, NL80211_PMSR_ATTR_MAX_PEERS, 4);
   ```

3. 返回上一层级

   调用 `nla_nest_end()`：

   ```C
   nla_nest_end(msg, peers);
   ```

   其中 `peers` 是第一步 `nla_nest_start()` 返回的 `nlattr` 指针。注意需按照进入层级的相反顺序调用此函数。

##### 参数配置

我们接下来进行 `NL80211_ATTR_PEER_MEASUREMENTS` 的配置。

首先进入 `NL80211_PMSR_ATTR_PEERS` 所在层级：

```C
pmsr = nla_nest_start(msg, NL80211_ATTR_PEER_MEASUREMENTS);
peers = nla_nest_start(msg, NL80211_PMSR_ATTR_PEERS);
```

然后，分别设置每个 peer（即 responder）的参数。 `NL80211_PMSR_ATTR_PEERS` 下隐含一个层级，其内容为多个 peer，参数的 index 为 peer 的 index。我们先进入每个 peer 对应的层级：

```C
struct nlattr *peer = nla_nest_start(msg, peer_index);
```

然后，按照上述方法分别设置 `NL80211_PMSR_PEER_ATTR_ADDR`，`NL80211_PMSR_PEER_ATTR_CHAN`，`NL80211_PMSR_PEER_ATTR_REQ  `和 `NL80211_PMSR_PEER_ATTR_RESP` 即可（详见 `iw/measurement.c` 的 `parse_ftm_target()`）。

至此，message 准备完成。

### 设置 Callback 并发送 Netlink Message

> Callback hooks and overwriting capabilities are provided in various places inside library to control the behaviour of several functions. All the callback and overwrite functions are packed together in struct `nl_cb` which is attached to a netlink socket or passed on to functions directly.

libnl 中，`nl_cb` 是一个封装好的类型，我们将 `nl_cb` 实例附在 socket 上，即可在 socket 接收到的 message 时调用给定的回调函数（回调函数并不与特定命令相关联，因此需要在回调函数内判断命令），从而实现 message 的接收与读取。

首先，调用 `nl_cb_alloc()` 并使用默认配置创建一个 `nl_cb` 实例：

```C
struct nl_cb *cb = nl_cb_alloc(NL_CB_DEFAULT);
```

> 需要判断 `cb` 是否新建成功（指针是否为空）

然后，将 `cb` 设置为当前 socket 的 callback：

```C
nl_socket_set_cb(state->nl_sock, cb);
```

然后，调用 `nl_send_auto()` 将之前创建的 message 发送至 socket：

```C
nl_send_auto(state->nl_sock, msg);
```

最后，设置 callback 函数。callback 函数的类型为：

```C
int (*)(struct nl_msg *, void *)
```

定义变量 `err`，并设置几个处理异常或结束消息的回调函数，如 `error_handler` 等：

```C
int err = 1;
nl_cb_err(cb, NL_CB_CUSTOM, error_handler, &err);
nl_cb_set(cb, NL_CB_FINISH, NL_CB_CUSTOM, finish_handler, &err);
nl_cb_set(cb, NL_CB_ACK, NL_CB_CUSTOM, ack_handler, &err);
```

> 这几个回调函数的实现参考 `iw/iw.c`

最后，调用 `nl_recvmsgs` 接收 netlink message，直到出现异常或通信结束：

```C
while (err > 0)
	nl_recvmsgs(state->nl_sock, cb);
```

至此，我们已经完成了 FTM 的配置与启动。在这里，我们暂时不需要设置处理测距结果的回调函数，因为我们先需要等待 FTM 测距进程启动，启动成功或失败后使得 `err <= 0` ，从而停止调用 `nl_recvmsgs()` 。若开启成功，接下来我们将设置处理测距结果的 callback。*（可能有理解错误）*



## 接收 FTM 结果

### 定义并实现回调函数

我们首先定义一个处理测距结果、类型为 `int (*)(struct nl_msg *, void *)` 的回调函数：

```C
static int handle_ftm_result(struct nl_msg *msg, void*);
```

函数实现的几个部分：

#### 获取 Attribute 数组

首先调用 `nlmsg_data` 获取 `msg` 的 generic header：

```C
struct genlmsghdr *gnlh = nlmsg_data(nlmsg_hdr(msg));
```

然后调用 `nla_parse()` 从 `msg` 中获取最高层级的 attribute，储存在 `tb` 中：

```C
struct nlattr *tb[NL80211_ATTR_MAX + 1];
nla_parse(tb, NL80211_ATTR_MAX, genlmsg_attrdata(gnlh, 0),
          genlmsg_attrlen(gnlh, 0), NULL, NULL);
```

>  此 netlink message 的命令通过 `gnlh->cmd` 访问，在这里我们需要判断其是否等于 `NL80211_CMD_PEER_MEASUREMENT_RESULT`。

#### 访问 FTM 测量结果

然后，我们就可以访问 FTM 结果了。访问结果的核心是 `nla_parse_nested()` 函数，其定义如下：

```C
static inline int nla_parse_nested(struct nlattr *tb[], int maxtype,
                                   const struct nlattr *nla,
                                   const struct nla_policy *policy,
                                   struct netlink_ext_ack *extack);
```

其中，`tb` 为储存下一级 attribute 的数组，`maxtype` 为下级 attribute 数量的最大值（定义于 `nl80211.h`），`nla` 为当前层级的 attribute。

以访问 `NL80211_ATTR_PEER_MEASUREMENTS - NL80211_PMSR_ATTR_PEERS - NL80211_PMSR_PEER_ATTR_RESP-NL80211_PMSR_RESP_ATTR_DATA - NL80211_PMSR_PEER_ATTR_RESP - NL80211_PMSR_FTM_RESP_ATTR_DIST_AVG` 为例：

首先定义一个 `nlattr` 指针数组 `pmsr`，其大小为下一级 attribute 最大值+1，在这里是 `NL80211_PMSR_ATTR_MAX + 1`：

```C
struct nlattr *pmsr[NL80211_PMSR_ATTR_MAX + 1];
```

然后，调用 `nla_parse_nested()` 访问所有 attribute：

```C
int err = nla_parse_nested(pmsr, NL80211_PMSR_ATTR_MAX,
			       		   tb[NL80211_ATTR_PEER_MEASUREMENTS], NULL, NULL);
```

然后，定义 `nlattr` 指针 `peer`，调用 `nla_for_each_nested` 宏定义遍历所有 peer，并访问其下层 attribute：

```C
struct nlattr *peer, *resp;
int i;
nla_for_each_nested(peer, pmsr[NL80211_PMSR_ATTR_PEERS], i) {
    nla_parse_nested(resp, NL80211_PMSR_RESP_ATTR_MAX,
                     tb[NL80211_PMSR_PEER_ATTR_RESP], NULL, NULL);
    struct nlattr *peer_tb[NL80211_PMSR_PEER_ATTR_MAX + 1];
    struct nlattr *resp[NL80211_PMSR_RESP_ATTR_MAX + 1];
    struct nlattr *data[NL80211_PMSR_TYPE_MAX + 1];
    struct nlattr *ftm[NL80211_PMSR_FTM_RESP_ATTR_MAX + 1];
    nla_parse_nested(peer_tb, NL80211_PMSR_PEER_ATTR_MAX, peer, NULL, NULL);
    nla_parse_nested(resp, NL80211_PMSR_RESP_ATTR_MAX,
                     peer_tb[NL80211_PMSR_PEER_ATTR_RESP], NULL, NULL);
    nla_parse_nested(data, NL80211_PMSR_TYPE_MAX,
                     resp[NL80211_PMSR_RESP_ATTR_DATA], NULL, NULL);
    nla_parse_nested(ftm, NL80211_PMSR_FTM_RESP_ATTR_MAX, data, NULL, NULL);

    int64_t dist;

    if (ftm[NL80211_PMSR_FTM_RESP_ATTR_DIST_AVG])
        dist = nla_get_s64(ftm[NL80211_PMSR_FTM_RESP_ATTR_DIST_AVG]);
}
```

其中，使用  `nla_get_s64()` 等函数解析 attribute。

> 注意每次调用 `nla_parse_nested()` 时均需判断返回值是否为 `0`（示例中省略）

以上为回调函数的示例。

### 设置 Callback

与前文中设置 Callback 的方法基本相同，不同之处是不需要设置 `error_handler ` 等回调函数，而需要注册我们的回调函数。

```C
struct nl_cb *cb = nl_cb_alloc(NL_CB_DEFAULT);
nl_socket_set_cb(state->nl_sock, cb);

nl_cb_set(cb, NL_CB_SEQ_CHECK, NL_CB_CUSTOM, no_seq_check, NULL);
nl_cb_set(cb, NL_CB_VALID, NL_CB_CUSTOM, handle_ftm_result, NULL);

while (1)
    nl_recvmsgs(state->nl_sock, cb);
```

其中，`nl_cb_set(cb, NL_CB_SEQ_CHECK, NL_CB_CUSTOM, no_seq_check, NULL);` 的作用是关闭 sequence checking，使得当接收到的消息与上述设置 message 时设置的 seq 不一致时不会停止接收信息（我们接收到的消息一定与执行 `NL80211_ATTR_PEER_MEASUREMENTS` 的 sequence 不同，因此在这里必须设置此命令）。`no_seq_check` 函数直接返回 `NL_OK` 即可。

> 目前尚未测试是否需要发送 `NL80211_CMD_PEER_MEASUREMENT_RESULT` 命令，可尝试在创建 `cb` 之前添加下面代码：
>
> ```C
> struct nl_msg *msg = nlmsg_alloc();
> if (!msg)
> 	return 1;
> genlmsg_put(msg, 0, NL_AUTO_SEQ, state->nl80211_id, 0, 0,
> 			NL80211_CMD_PEER_MEASUREMENT_RESULT, 0);
> nl_send_auto(state->nl_sock, msg);
> ```



## 目前问题

1. 配置 FTM 时，不需要逐一设置所有 attribute，那么哪些参数是必须提供，否则无法进行测距的？

   参考 `nl80211.h` 中对每个枚举变量的说明，看是否为 optional

2. 以上述方法获得的测距结果与 responder 相关联，其 `NL80211_PMSR_FTM_RESP_ATTR_DIST_AVG`、`NL80211_PMSR_FTM_RESP_ATTR_DIST_VARIANCE` 等值是否为一个 burst 中所得所有结果的统计值？

3. 目前没有通过 Linux 的 API 直接访问每一个 FTM 帧中各数据的方法。有没有可能通过修改 Linux 内核，获取 FTM 帧中的所有参数？