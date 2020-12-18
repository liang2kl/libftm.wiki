## 配置文件的格式

参见 `config.h`

## 编译与运行

```
gcc -g main.c config.c ftm.c types.c -I /usr/include/libnl3 -lnl-3 -lnl-genl-3 -o ftm.out
```

运行：

```
sudo ./ftm.out <config_file_path> <interface_name> <attemps>
```

其中 `<config_file_path>` 为配置文件的相对或绝对路径，`<interface_name>` 为网卡接口名称，`<attemps>` 为进行测距的次数