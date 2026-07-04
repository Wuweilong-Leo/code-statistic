# LoC — 代码行数统计工具

自动识别项目中的编程语言，按语言分类统计代码行数、注释行数和空行数。

## 功能

- 🔍 **自动语言识别** — 支持 30+ 种编程语言，无需手动配置
- 📊 **按语言分类** — 代码行 / 注释行 / 空行 分开统计
- 📁 **按文件排名** — Top 50 代码量最大的文件
- 📄 **导出 HTML** — 生成带占比条的漂亮报告
- 🎨 **暗色主题 GUI** — Catppuccin 风格，支持拖拽目录
- 🖥️ **独立 EXE** — 双击即用，无需安装 Python

## 支持的语言

C, C++, Python, Java, Go, Rust, JavaScript, TypeScript, C#, Swift, Kotlin, Scala,
PHP, Ruby, Shell, Lua, SQL, Assembly, HTML, CSS, Vue, Zig, OCaml, Haskell,
Erlang, Elixir, Clojure, Lisp, Perl, Vim, Dart, ObjC, R ...

## 使用

### GUI 版本（推荐）

双击 `LoC.exe`，选择项目路径，点击「开始统计」。

### 命令行

```bash
python loc.py                     # 统计当前目录
python loc.py /path/to/project    # 统计指定项目
python loc.py --top 10            # 显示代码量最多的前 10 个文件
```

## 截图

*选择项目路径 → 点击统计 → 按语言查看结果 → 导出 HTML 报告*

## 构建

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name LoC loc.py
```

## License

MIT
