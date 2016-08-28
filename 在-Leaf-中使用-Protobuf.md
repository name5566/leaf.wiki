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