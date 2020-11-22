## overflow page

see [#36](https://github.com/QingQiz/NMSqL/issues/36)

## interface data format

### VM & DB-Engine

> 括号中代表字节数

- vm传入数据：

  `[len(2),flag(1),null(1),string(len)]+`

- vm返回数据

  `len(4)[len(2),flag(1),null(1),string(len)]+`