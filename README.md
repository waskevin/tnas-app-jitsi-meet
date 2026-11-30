# Jitsi Meet for TerraMaster TOS


## 应用信息

- 上游项目：https://jitsi.org/Projects/JitsiMeet
- Docker 镜像：`jitsi/web:web-1.0.9300-1`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name jitsi-meet --restart unless-stopped -e TZ=Asia/Shanghai jitsi/web:web-1.0.9300-1
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

