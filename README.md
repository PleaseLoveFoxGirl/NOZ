# NOZ

> NGINX 1.31.9 的整数尺寸安全实验分支。

NOZ 保留 NGINX 的服务器与模块架构，围绕内存分配、容器扩容、HTTP 响应头和 HTTP/3/QPACK 编码中的尺寸计算，加入 checked arithmetic、饱和累计与边界测试。

**状态声明：**这是局部加固实验，不是完整安全审计、生产认证或“全库无整数溢出”证明。所有结论仅适用于实际审阅过的代码路径和测试配置。

## 改造内容

### Checked-size 算术层

`src/core/private/include/ngx_math.h` 提供无外部依赖的内部辅助函数：

- `ngx_priv_math_valid_size()`：拒绝保留的溢出哨兵尺寸。
- `ngx_priv_math_add_size()`、`ngx_priv_math_mul_size()`、`ngx_priv_math_add_uint()`：检查加法和乘法，失败返回 `NGX_ERROR` 并写入哨兵值。
- `ngx_priv_math_sat_add_size()`、`ngx_priv_math_sat_mul_size()` 及 `acc2..acc5`：用于编码长度累计。
- `ngx_priv_math_align_up_size()`：要求对齐值为非零 2 的幂，并在取整前检查加法溢出。
- GCC/Clang 可用时使用溢出内建函数；定义 `NGX_PRIV_MATH_NO_BUILTIN` 时走可移植回退路径。

### 已接入的主要调用路径

- `src/core/ngx_palloc.c`：内存池创建、普通分配和对齐分配。
- `src/core/ngx_array.*`、`src/core/ngx_list.*`：容量增长、元素数量/尺寸乘法及偏移计算。
- `src/core/ngx_buf.c`、`src/core/ngx_thread_pool.c`：缓冲区链和线程任务分配。
- `src/http/ngx_http_request_body.c`：请求体缓冲区尺寸增长。
- `src/http/ngx_http_header_filter_module.c`：响应头与 Early Hints 长度预估。
- `src/http/ngx_http_special_response.c`：响应头分配失败时的错误收敛路径。
- `src/http/v3/ngx_http_v3_encode.c`、`src/http/v3/ngx_http_v3_filter_module.c`：HTTP/3/QPACK 编码长度预估。

请以源码为准核对当前分支实际调用点；本节不是对整个 NGINX 及第三方模块的覆盖声明。

## 测试材料

仓库当前包含以下测试材料：

| 文件 | 用途 | 额外条件 |
| --- | --- | --- |
| `tests/ngx_private_math_test.c` | checked/saturating arithmetic 边界 | 独立编译 |
| `tests/ngx_http_v3_size_test.c` | HTTP/3/QPACK 长度预估 | 链接匹配的 NGINX HTTP/3 对象 |
| `tests/ngx_http_safety_test_module.c` | 模拟分配失败及尺寸异常 | 仅用于测试构建 |
| `tests/nginx-safety.conf` | 本地安全回归配置模板 | 按构建目录调整路径 |
| `tests/ngx_http_h3_safety_client.py` | HTTP/3 客户端回归 | Python `aioquic` 与 QUIC 服务端 |
| `tests/ngx_private_math_bench.c` | 算术实现微基准 | 结果依赖编译器与硬件 |

**重要：**测试文件存在不代表它们已经组成统一测试套件，也不代表 CI 已执行或全部通过。运行前应检查每个文件的编译依赖、链接对象、监听地址和配置路径，并仅在隔离的本地环境执行。

## 构建

NOZ 使用 NGINX 的 `configure` 流程。先查看目标平台和模块选项：

```sh
./configure --help
```

最小默认配置示例：

```sh
./configure
make -j"$(getconf _NPROCESSORS_ONLN 2>/dev/null || echo 2)"
```

这不会自动启用 TLS、HTTP/3/QUIC 或所有可选模块。需要相应功能时，必须显式传入匹配的 `--with-*`、`--add-module` 或 `--add-dynamic-module` 参数，并安装开发依赖。构建产物默认位于 `objs/`；可用 `objs/nginx -V` 检查实际编译参数。

不要直接覆盖系统正在运行的 NGINX。先在隔离目录验证配置和二进制，再安排部署与回滚。

## 安全与兼容性边界

- 本项目不是完整安全审计，也不构成生产部署认证。
- 尺寸检查只覆盖已接入的代码路径；不能据此推断整个 NGINX、所有模块或第三方依赖均已消除整数溢出风险。
- 分配失败路径、HTTP 状态收敛和 HTTP/3 编码行为应通过目标配置的动态测试验证。
- 测试模块和配置仅用于隔离回归，不应暴露到公网服务。
- 同步上游安全更新时，应逐项审查补丁上下文、冲突和行为变化；不要以盲目覆盖或强制合并替代审查。

## 上游资料与反馈

- [NGINX 官方文档](https://nginx.org/en/docs/)
- [NGINX 官方源码仓库](https://github.com/nginx/nginx)
- [变更记录](CHANGES)
- [问题反馈](SUPPORT.md)
- [安全问题报告](SECURITY.md)

报告问题时请附操作系统、编译器版本、完整 configure 参数、复现步骤和实际输出。未修复的安全问题请按 SECURITY.md 指引私下报告。

## 许可证

本仓库许可证见 [LICENSE](LICENSE)：BSD 2-Clause。
