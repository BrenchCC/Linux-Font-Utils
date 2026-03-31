# Linux Font Utils

Linux 字体相关工具集合。

## font_test.py

测试 matplotlib 中文字体显示效果。

### 安装

```bash
pip install -U mplfonts
```

### 初始化

首次使用需初始化字体配置：

```bash
mplfonts init
```

### 使用

```bash
python font_test.py
```

脚本会依次展示各字体的渲染效果：
- Noto Sans Mono CJK SC (Noto等宽)
- Noto Serif CJK SC (Noto宋体)
- Noto Sans CJK SC (Noto黑体)
- Source Han Serif SC (思源宋体)
- Source Han Mono SC (思源等宽)
- SimHei (微软雅黑)