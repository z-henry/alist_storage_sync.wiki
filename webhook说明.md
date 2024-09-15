# webhook
在检测到alist得复制任务全部完成时，会回调提供的url地址
会将所有的复制任务根据目标文件的父目录进行分组去重后，同意进行回调

##数据体
```json
"Updates":[
    {"Path": "done_path_after_distinct_1"},
    {"Path": "done_path_after_distinct_2"},
    ....
]
```