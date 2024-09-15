# /sync

此接口用于在指定的源路径 (`src`) 和目标路径 (`dst`) 之间执行同步操作。客户端通过发送 `POST` 请求到 `/sync` 端点来触发同步过程。

## 请求说明

- **URL**：`/sync`
- **方法**：`POST`
- **请求头**：
  - `Content-Type: application/json`
- **请求体**：JSON 格式

## 请求参数

| 参数名    | 类型    | 必填 | 说明                                                         |
| --------- | ------- | ---- | ------------------------------------------------------------ |
| `src`     | 字符串  | 是   | 源路径，指定需要同步的源目录或文件。                         |
| `dst`     | 字符串  | 否   | 目标路径，指定同步的目的地。如果未提供，系统将尝试根据 `src`和配置中的`task`信息来推断目标路径。 |
| `refresh` | 布尔值  | 否   | 是否强制刷新同步，默认为 `False`。                           |

## 请求示例

```json
{
  "src": "/path/to/source",
  "dst": "/path/to/destination",
  "refresh": true
}
```

## 响应说明

### 成功响应

- **状态码**：`200 OK`
- **响应体**：

  ```json
  {
    "status": "success",
    "message": "Sync initiated from /path/to/source to /path/to/destination"
  }
  ```

### 错误响应

1. **缺少 `src` 参数**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "param src is required"
     }
     ```

2. **无法推断 `dst` 参数**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "param dst is required"
     }
     ```

3. **其他错误**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "An error occurred: <错误信息>"
     }
     ```
