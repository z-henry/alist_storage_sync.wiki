# /sync（不再维护）

此接口用于在指定的源路径 (`src`) 和目标路径 (`dst`) 之间执行同步操作。客户端通过发送 `POST` 请求到 `/sync` 端点来触发同步过程。
当没有指定`dst`路径。程序会根据`src`来推断从属于哪个定时任务，从而补全dst路径
程序将从最深层目录逐级向上检查对应的目录是否存在 alist 的缓存中，直到找到为止，然后强制刷新该层级的缓存。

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

## 请求示例

```json
{
  "src": "/path/to/source",
  "dst": "/path/to/destination"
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
# /update/common/{id}

此接口用于针对指定的任务 `id`，从公共源路径执行数据同步操作。客户端通过发送 `POST` 请求到 `/update/common/{id}` 端点来触发同步过程。
当没有指定`dst`路径。程序会任务 `id` 读取对应定时任务的信息，补全dst路径
程序将从最深层目录逐级向上检查对应的目录是否存在 alist 的缓存中，直到找到为止，然后强制刷新该层级的缓存。

## 请求说明

- **URL**：`/update/common/{id}`
- **方法**：`POST`
- **请求头**：
  - `Content-Type: application/json`
- **请求体**：JSON 格式

## 请求参数

| 参数名 | 类型   | 必填 | 说明                                                         |
| ------ | ------ | ---- | ------------------------------------------------------------ |
| `src`  | 字符串 | 是   | 源路径，指定需要同步的源目录或文件。                         |
| `dst`  | 字符串 | 否   | 目标路径，指定同步的目的地。如果未提供，系统据 `src` 和提供的任务 `id` 推断目标路径。 |

**注意**：`{id}` 是 URL 路径参数，表示任务的唯一标识符，必须提供。

## 请求示例

```json
{
  "src": "/path/to/source",
  "dst": "/path/to/destination"
}
```

## 响应说明

### 成功响应

- **状态码**：`200 OK`
- **响应体**：

  ```json
  {
    "status": "success",
    "message": "Sync initiated task:{id} from /path/to/source to /path/to/destination"
  }
  ```

### 错误响应

1. **任务未找到**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "task:{id} not found"
     }
     ```

2. **缺少 `src` 参数**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "task:{id} param src is required"
     }
     ```

3. **`src` 路径不匹配**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "task:{id} src path do not match \"/path/to/source\""
     }
     ```

4. **其他错误**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "An error occurred: <错误信息>"
     }
     ```

## 说明

- 在请求中，`src` 参数是必填的，用于指定需要同步的源路径。
- 如果未提供 `dst` 参数，系统会根据已有的任务配置尝试推断目标路径。
- 如果指定的任务 `id` 未找到，系统将返回错误信息。

# /update/aliyunsub/{id}

此接口用于针对指定的任务 `id`，从阿里云订阅源路径执行数据同步操作。客户端通过发送 `POST` 请求到 `/update/aliyunsub/{id}` 端点来触发同步过程。 
对应项目[aliyundrive-subscribe](https://github.com/adminpass/aliyundrive-subscribe)
程序将从最深层目录逐级向上检查对应的目录是否存在 alist 的缓存中，直到找到为止，然后强制刷新该层级的缓存。

## 请求说明

- **URL**：`/update/aliyunsub/{id}`
- **方法**：`POST`
- **请求头**：
  - `Content-Type: application/json`
- **请求体**：JSON 格式

**注意**：`{id}` 是 URL 路径参数，表示任务的唯一标识符，必须提供。

## 请求参数

| 参数名       | 类型     | 必填 | 说明                            |
| ------------ | -------- | ---- | ------------------------------- |
| `toFileName` | 字符串   | 是   | 同步的文件名。                   |
| `title`      | 字符串   | 是   | 目录名称或标题，用于构建路径。    |

## 请求示例

```json
{
  "toFileName": "example_file.txt",
  "title": "example_directory"
}
```

## 响应说明

### 成功响应

- **状态码**：`200 OK`
- **响应体**：

  ```json
  {
    "status": "success",
    "message": "Sync initiated task:{id} from {task.src} to {task.dst}"
  }
  ```

  - `{id}`：任务的唯一标识符。
  - `{task.src}`：同步的源路径。
  - `{task.dst}`：同步的目标路径。

### 错误响应

1. **未订阅更新**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "not subscribe update"
     }
     ```

   - **说明**：当 `toFileName` 参数的值为 `"<no value>"` 时，表示未订阅更新。

2. **任务未找到**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "task:{id} not found"
     }
     ```

   - **说明**：指定的任务 `id` 未在系统中找到。

3. **其他错误**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "An error occurred: <错误信息>"
     }
     ```

   - **说明**：发生未知错误时返回，`<错误信息>` 将包含具体的错误描述。

## 说明

- **参数要求**：
  - `toFileName` 和 `title` 参数都是必填的，用于构建同步的源路径和目标路径。
- **任务匹配**：
  - 系统会根据提供的 `id` 在已配置的任务列表中查找对应的任务。如果未找到，将返回错误信息。

## 注意事项

- **请求头**：确保请求头中包含正确的 `Content-Type`，即 `application/json`。
- **数据格式**：请求体必须是有效的 JSON 格式，包含所需的参数。
- **异常处理**：如果请求数据格式不正确或发生服务器内部错误，将返回相应的错误响应。


# /update/movie-pilot/{id}

此接口用于针对指定的任务 `id`，根据 Movie Pilot 传递的数据执行同步操作。客户端通过发送 `POST` 请求到 `/update/movie-pilot/{id}` 端点来触发同步过程。
对应项目[MoviePilot](https://github.com/jxxghp/MoviePilot)，需要在插件市场中安装`webhook`插件
程序将从最深层目录逐级向上检查对应的目录是否存在 alist 的缓存中，直到找到为止，然后强制刷新该层级的缓存。

## 请求说明

- **URL**：`/update/movie-pilot/{id}`
- **方法**：`POST`
- **请求头**：
  - `Content-Type: application/json`
- **请求体**：JSON 格式

**注意**：`{id}` 是 URL 路径参数，表示任务的唯一标识符，必须提供。

## 请求参数 
`webhook`提供的固定格式

| 参数名                                       | 类型             | 必填 | 说明                                                         |
| -------------------------------------------- | ---------------- | ---- | ------------------------------------------------------------ |
| `type`                                       | 字符串           | 是   | 必须为 `"transfer.complete"`，用于确认传输已完成。            |
| `data`                                       | 对象             | 是   | 包含传输信息的数据。                                          |
| `data.transferinfo.success`                  | 布尔值           | 是   | 指示传输是否成功，必须为 `true`。                             |
| `data.transferinfo.file_list_new`            | 字符串数组       | 是   | 新的文件列表，需要进行同步的文件路径列表。                    |

## 请求示例

```json
{
  "type": "transfer.complete",
  "data": {
    "transferinfo": {
      "success": true,
      "file_list_new": [
        "/mounted/path/to/file1.txt",
        "/mounted/path/to/file2.txt"
      ]
    }
  }
}
```

## 响应说明

### 成功响应

- **状态码**：`200 OK`
- **响应体**：

  ```json
  {
    "status": "success",
    "message": "Sync initiated task:{id} from {task.src} to {task.dst}"
  }
  ```

  - `{id}`：任务的唯一标识符。
  - `{task.src}`：同步的源路径。
  - `{task.dst}`：同步的目标路径。

### 错误响应

1. **无效的 `type` 参数**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "not transfer.complete"
     }
     ```

   - **说明**：`type` 参数必须为 `"transfer.complete"`。

2. **传输未成功**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "transferinfo not success"
     }
     ```

   - **说明**：`data.transferinfo.success` 必须为 `true`。

3. **任务未找到**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "task:{id} not found"
     }
     ```

   - **说明**：指定的任务 `{id}` 未在系统中找到。

4. **其他错误**

   - **状态码**：`400 Bad Request`
   - **响应体**：

     ```json
     {
       "status": "fail",
       "message": "An error occurred: <错误信息>"
     }
     ```

   - **说明**：发生未知错误时返回，`<错误信息>` 将包含具体的错误描述。

## 说明

- **参数要求**：
  - 需要保证对应定时任务中配置了正确的mounted_path
- **任务匹配**：
  - 系统会根据提供的 `id` 在已配置的任务列表中查找对应的任务。如果未找到，将返回错误信息。

## 注意事项

- **请求头**：确保请求头中包含正确的 `Content-Type`，即 `application/json`。
- **数据格式**：请求体必须是有效的 JSON 格式，包含所需的参数。
- **错误处理**：如果请求数据格式不正确或发生服务器内部错误，将返回相应的错误响应。