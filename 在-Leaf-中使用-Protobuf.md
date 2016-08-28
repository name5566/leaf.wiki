本文假定你已经仔细阅读过 [TUTORIAL](https://github.com/name5566/leaf/blob/master/TUTORIAL_ZH.md)

## 一个简单的上手

在开始本范例之前，请确保已经获取了 [Leaf](https://github.com/name5566/leaf) 和 [Leafserver](https://github.com/name5566/leafserver) 并且正确配置（否则请阅读 [TUTORIAL](https://github.com/name5566/leaf/blob/master/TUTORIAL_ZH.md) 中相关内容）。

### 使用默认的 Protobuf Processor

编辑 Leafserver 中的文件 [msg.go](https://github.com/name5566/leafserver/blob/master/src/server/msg/msg.go)：

```
package msg

import (
	"github.com/name5566/leaf/network/protobuf"
)

// 使用 Protobuf 消息处理器
var Processor = protobuf.NewProcessor()

func init() {

}
```

我们在 msg.go 相同目录下创建一个 test.proto 文件，内容如下：

```
package msg;

message Hello {
	required string name = 1;
}
```

这里定义了一个 Hello 消息。编译 test.proto 文件（对此不了解？请先阅读《[在 Golang 中使用 Protobuf](https://github.com/name5566/leaf/wiki/%E5%9C%A8-Golang-%E4%B8%AD%E4%BD%BF%E7%94%A8-Protobuf)》一文）得到 test.pb.go 文件：

```
```