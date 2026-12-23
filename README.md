# llama-build

在 Windows 上构建带 LLGuidance 和 CUDA 的 llama.cpp b12977。普通工具可通过
`tool_parameter_constraints` 按请求限制已声明参数，例如动态指定字符串和数值枚举。
约束只参与采样，模板继续使用原始工具定义。调用方可通过 `/props` 检查版本。

单个字符串正文仍可用 `function.input_grammar` 指定 Lark 语法，两种工具可在同一请求中混用。
引擎在一次连续生成中完成工具选择与参数约束，输出继续使用原生 `tool_calls`。
新增可由现有自动解析器和编码机制描述的格式，只增加模板与用例，不新增 C++ 格式分支。

- [动态参数约束和请求示例](patches/README.md#tool-parameter-constraints) · [Lark 接口与实现限制](patches/README.md)
- [无模型测试数据](formats/tests.json)、[数据扩展测试模板](formats/runtime-new-format.jinja)
- [构建流程](.github/workflows/build-llama.yml)
- [运行与验证说明](.github/workflows/README.md)
- [参数约束开发记录](docs/开发记录%20Development%20Record/2026-12-24%20原生工具参数约束.md) · [b12977 本地验证记录](docs/运行记录%20Run%20Record/2026-12-24%20b12977%20参数约束验证.md)

`codex/runtime-tool-formats` 分支的补丁、测试数据及工作流变更会触发 CPU 测试和 Windows
CUDA 构建，也可以手动启动。产物保留 14 天，不自动发布 Release。编译、无模型验证、
真实模型验收和 AIOS 集成分别记录，不能互相替代。
