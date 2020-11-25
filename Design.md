## overflow page

see [#36](https://github.com/QingQiz/NMSqL/issues/36)

## interface data format

### VM & DB-Engine

> 括号中代表字节数

- vm传入数据：

  `[len(2),flag(1),null(1),string(len)]+`

- vm返回数据

  `len(4)[len(2),flag(1),null(1),string(len)]+`

关于各种数据类型对应的结构：

+ `int`: len=4 flag=1 四个字节分别为 `x>>24` `x>>16&0xff` `x>>8&0xff` `x&0xff`
+ `double`: len=8 flag=2 分别为 `(*(unsigned long long*)&x)>>56` `(*(unsigned long long*)&x)>>48&0xff` 以此类推
+ `string`: len=string长度 flag=3 
+ `null`: len=0 flag=4

如果cursor已经到达end，则返回数据第一个len=0