# 可移植工具契约示例

这是自编的只读查询示例，说明描述、输入与分页结果如何配合。不是已接入的真实工具，也不是任意 MCP／模型 API 可直接发送的完整请求。宿主外层包装、鉴权与 Schema 子集需另外核对。

## 名称与描述

名称：`inventory_list_compute_instances`

描述：列出当前已授权连接在指定区域内的计算实例，可按状态筛选。用户需要盘点计算资源时调用；对象存储使用对应存储工具。`connection_id` 与 `region` 从连接和区域发现结果取得，不猜测；`cursor` 只使用前页返回值。返回稳定实例标识、当前页数据、继续游标与已查询范围；单页结果不代表全部区域或全部实例。

## 输入 Schema

```json
{
  "type": "object",
  "properties": {
    "connection_id": {
      "type": "string",
      "minLength": 1,
      "description": "已授权连接的标识，来自连接发现结果；服务端仍须验证归属与权限"
    },
    "region": {
      "type": "string",
      "minLength": 1,
      "description": "该连接可查询的区域编码，来自区域发现结果"
    },
    "state": {
      "type": "string",
      "enum": ["running", "stopped"],
      "description": "可选状态筛选；省略表示不按状态过滤，不接受 null"
    },
    "page_size": {
      "type": "integer",
      "minimum": 1,
      "maximum": 100,
      "description": "单页最多返回条数，省略时服务端使用 50；不是总量上限"
    },
    "cursor": {
      "type": "string",
      "minLength": 1,
      "description": "不透明分页游标；首请求省略，后续使用上一页返回值并保持其他查询参数不变"
    }
  },
  "required": ["connection_id", "region"],
  "additionalProperties": false
}
```

首次请求示例：

```json
{"connection_id":"demo-connection","region":"demo-region","state":"running","page_size":50}
```

这里的标识是 fixture 值，真实调用不能直接照抄。此 Schema 使用可选字段，不能未经转换就称为某模型 Strict 模式兼容。

## 结果语义

下列封装只是示例。已有响应格式可用等价字段表达，不必为了采用指南改接口。

```json
{
  "status": "success",
  "data": [{"id": "demo-instance-1", "state": "running"}],
  "page": {"returned_count": 1, "next_cursor": "demo-next", "total_matching": null},
  "coverage": {"region": "demo-region", "query_complete": false},
  "request_id": "demo-request-1"
}
```

- `success` 表示当前页调用成功；`query_complete: false` 表示仍需继续，不能宣称查询已完整。
- `returned_count` 是这一页条数；`total_matching: null` 表示总量未知。即使游标耗尽，也只证明当前查询范围完成，不证明全账号或其他区域已查。
- 成功空结果用空数组、零条、无下一页和查询已完成表达。下游失败则返回错误，不能生成同样的空结果。
- 请求失败的可操作反馈示例：

```json
{
  "status": "error",
  "error": {
    "code": "REGION_UNAVAILABLE",
    "message": "当前连接不支持所请求的区域",
    "retryable": false,
    "next_action": "重新查询此连接的可用区域，并在修正 region 后发起新请求"
  },
  "request_id": "demo-request-2"
}
```

服务端需验证连接权限、区域有效性、状态值、页大小和游标与查询的一致性。不能只依靠描述要求模型遵守。
