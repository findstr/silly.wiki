##netpacket

silly默认使用netpacket模块对客户端的数据进行打包和解包。

netpacket模块数据包格式为两个大端字节数据包长， 后面跟相应字节个长度。

即如果发送字符串"hello", 那么使用netpacket打包（或netpacket解包时所需要的数据包）的格式如下所示：

    0x05 0x00 'h' 'e' 'l' 'l' 'o'

##netstream

netstream模块主要应用于redis/mysql/http等通信解包。

netstream模块主要作用是为每一个socket数据cache所接收到的数据， 并提供诸如：

- read
- readline

接口方便对于不固定协议的解析。
