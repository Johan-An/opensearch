# OpenSearch Docker Compose Setup

此项目包含用于启动双节点 OpenSearch 集群及 OpenSearch Dashboards 的 Docker Compose 配置。

## 包含的服务

*   **opensearch-node1**: OpenSearch 主节点/数据节点。
*   **opensearch-node2**: OpenSearch 主节点/数据节点。
*   **opensearch-dashboards**: OpenSearch 的可视化界面。

## 前置条件

确保已安装以下软件：

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## 快速开始

### 1. 启动集群

在项目根目录下运行以下命令以启动所有服务：

```bash
docker-compose up -d
```

### 2. 访问服务

*   **OpenSearch API**: [https://localhost:9200](https://localhost:9200)
    *   注意：OpenSearch 默认启用了 HTTPS，且使用自签名证书，浏览器可能会提示不安全，请忽略并继续。
*   **OpenSearch Dashboards**: [http://localhost:5601](http://localhost:5601)

### 3. 默认凭证

*   **用户名**: `admin`
*   **密码**: `A123#45$67u8` (在 `docker-compose.yml` 的 `OPENSEARCH_INITIAL_ADMIN_PASSWORD` 环境变量中定义)

> **警告**: 此密码仅供演示使用，生产环境中请务必修改。

### 4. 停止服务

运行以下命令停止并移除容器：

```bash
docker-compose down
```

如果需要同时删除数据卷（清除所有数据），请运行：

```bash
docker-compose down -v
```

## 配置详情

### 端口映射

| 服务 | 容器端口 | 主机端口 | 描述 |
| :--- | :--- | :--- | :--- |
| opensearch-node1 | 9200 | 9200 | OpenSearch HTTP REST API |
| opensearch-node1 | 9600 | 9600 | Performance Analyzer |
| opensearch-dashboards | 5601 | 5601 | OpenSearch Dashboards Web 界面 |

### JVM 内存设置

每个 OpenSearch 节点配置了 512MB 的堆内存 (`-Xms512m -Xmx512m`)。如果您的机器内存充足，可以在 `docker-compose.yml` 中调整 `OPENSEARCH_JAVA_OPTS` 以获得更好的性能。

### Linux 主机特别说明

如果您在 Linux 环境下运行，可能需要调整 `vm.max_map_count` 内核参数以避免启动失败：

```bash
sysctl -w vm.max_map_count=262144
```

要使其永久生效，请更新 `/etc/sysctl.conf` 文件。
