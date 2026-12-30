# 七牛云全自动证书申领服务
1. 基于七牛云sdk，七牛云api，caddy的certMagic等开发。
2. 目前配置只支持aliyun的方案,其余没进行适配和测试
3. 目前已经完成v1.0.0版本




## Nacos SDK v2

配置仍通过 `NACOSDSN` 读取，DSN 格式、用户名/密码、namespace、group 和 dataId 不变；未指定 namespace 或指定 `public` 时读取公共命名空间。
SDK v2.3.6 使用 gRPC；部署时除了 Nacos HTTP 端口，还要确认应用容器可连接其对应 gRPC 端口（默认 HTTP 端口 + 1000，例如 8848/9848）。
原 SDK snapshot/cache 与应用本地配置后备路径保留；空或不存在的配置视为读取失败，避免 Viper 读取出零值配置。

使用隔离在回环地址上的 Nacos 2.5.2 / 3.2.0 实例进行闭环验证（需预先创建专用非 public namespace；凭据通过环境变量提供）：

```bash
export NACOS_TEST_ADDR=127.0.0.1:18848
export NACOS_TEST_NAMESPACE=your-test-namespace
# 按测试实例设置 NACOS_TEST_USERNAME、NACOS_TEST_PASSWORD
go test ./config -run TestNacosConfigIntegration -count=1
```

测试仅发布/读取/清理唯一 group 中的合成配置，不启动业务进程或访问生产服务。
