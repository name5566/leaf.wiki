本文假定你已经仔细阅读过 [TUTORIAL](https://github.com/name5566/leaf/blob/master/TUTORIAL_ZH.md)

## 一个简单的上手

在开始本范例之前，请确保已经获取了 [Leaf](https://github.com/name5566/leaf) 和 [Leafserver](https://github.com/name5566/leafserver) 并且正确配置（否则请阅读 [TUTORIAL](https://github.com/name5566/leaf/blob/master/TUTORIAL_ZH.md) 中相关内容）。

### 使用默认的 Protobuf Processor

编辑 Leafserver 中的文件 [msg/msg.go](https://github.com/name5566/leafserver/blob/master/src/server/msg/msg.go)：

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

这里定义了一个 Hello 消息。编译 test.proto 文件（对此不了解？请先阅读《[在 Golang 中使用 Protobuf](https://github.com/name5566/leaf/wiki/%E5%9C%A8-Golang-%E4%B8%AD%E4%BD%BF%E7%94%A8-Protobuf)》一文）得到 test.pb.go 文件（假定在 test.proto 当前目录下执行以下命令）：

```
protoc --go_out=. test.proto
```

现在开始注册我们的 Hello 消息。编辑 msg.go 文件，修改 init 函数：

```
func init() {
	// 这里我们注册了消息 Hello
	Processor.Register(&Hello{})
}
```

接下来处理 Hello 消息的路由。这里，我们将 Hello 消息路由到 game 模块中。打开 LeafServer gate/router.go，敲入如下代码：

```
package gate

import (
    "server/game"
    "server/msg"
)

func init() {
    // 这里指定消息 Hello 路由到 game 模块
    msg.Processor.SetRouter(&msg.Hello{}, game.ChanRPC)
}
```

一切就绪，我们现在可以在 game 模块中处理 Hello 消息了。打开 LeafServer game/internal/handler.go，敲入如下代码：

```
package internal

import (
	"github.com/golang/protobuf/proto"
	"github.com/name5566/leaf/gate"
	"github.com/name5566/leaf/log"
	"reflect"
	"server/msg"
)

func init() {
	// 向当前模块（game 模块）注册 Hello 消息的消息处理函数 handleHello
	handler(&msg.Hello{}, handleHello)
}

func handler(m interface{}, h interface{}) {
	skeleton.RegisterChanRPC(reflect.TypeOf(m), h)
}

func handleHello(args []interface{}) {
	// 收到的 Hello 消息
	m := args[0].(*msg.Hello)
	// 消息的发送者
	a := args[1].(gate.Agent)

	// 输出收到的消息的内容
	log.Debug("hello %v", m.GetName())

	// 给发送者回应一个 Hello 消息
	a.WriteMsg(&msg.Hello{
		Name: proto.String("client"),
	})
}
```

到这里，一个简单的范例就完成了。