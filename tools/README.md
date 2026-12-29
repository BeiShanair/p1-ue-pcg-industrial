# tools/

这里放 P1 的 Python 小工具（规划于 W7，约 1—2 天完成）：

- `module_manifest.csv` / `module_manifest.yaml`：模块清单（名称、类别、尺寸、轴心、备注）。
- `build_module_datatable.py`：校验清单（重复命名 / 缺字段 / 尺寸异常）→ 导出 UE 可读的 DataTable CSV。
- `README.md`：怎么运行、输入输出示例。

## 现在可以做的准备（W2—W4 模块确定后）

每新增一个工业模块，就在清单里记一行；到 W7 只需要写脚本把它导出，不需要重新整理数据。
