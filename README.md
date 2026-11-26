# 可更新抽检待办视图的目标绑定与整组接管

合成清册列出启动前的关系及设备事实。两份事件使用同一清册，分别从头开始。出现于记录中的请求不保证已经受理，结果记录可能比申请更晚到达。

## 资料约定

`examples/inventory.json` 是清册。事件文件每行一个 JSON 对象，`at` 为到达记录端的演练时钟，同一时刻按文件顺序。业务发生顺序另由实际的事务位置、版本或设备观察给出。字段解释如下。

待办视图的列与行契约如下。报告按 sample 分组，先取最大 version 的全部报告，并在这些报告中列出异常的行。处置状态 closed 的不出现在视图。视图记录采用样品、报告和见到的处置版本标识，可映射到按 sample 唯一的处置行。报告列只读，允许修改处置负责人、备注、状态，必要时可补建处置。每组 capacity 同时限制 open 处置数量。roles 声明客户端能影响的责任组。

examples/shift.jsonl 是值班记录，examples/comparison.jsonl 是独立对照。

## 本地运行

在项目根目录使用 Python 3.11 和标准库中的 SQLite。

```sh
python3 sources.py examples
python3 -m unittest discover -s tests -v
```

浏览程序将原样资料导入内存库，显示各来源记录数和 SQLite 完整性结果。使用 `--database` 可选定一个新文件持有同样的原始资料。
