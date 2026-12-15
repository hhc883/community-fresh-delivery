# 社区团购与生鲜配送平台（苍穹外卖二次开发）

> 社区团购 / 生鲜自提 · Spring Boot 2.7.3 + MySQL 8 + Redis + uniapp(Vue3) H5 + Nginx 管理端

## 模块说明

| 目录 | 说明 | 地址 |
|------|------|------|
| `backEnd/` | Spring Boot 后端（Maven 多模块：sky-common / sky-pojo / sky-server），含 `sky_take_out.sql` 及增量 SQL | http://localhost:8080 |
| `front/` | uniapp(Vue3) 用户端 H5（CLI 工程，支持 H5 / 微信小程序） | http://localhost:5174 |
| `backEnd/Web/nginx-1.20.2/html/sky/` | 管理端前端构建产物（社区团购与生鲜配送管理平台，Vue2），由 Nginx 托管并反代 `/api/` 到后端 | http://localhost/ |
| `backEnd/WeiXinApp/` | 旧版微信小程序（保留，当前主流程使用 H5 用户端） | 微信开发者工具导入 |
| `deploy/` | 部署配置模板（Nginx HTTPS / 备份 / systemd） | - |
| `docs/`、`.agents/`、`tools/` | 开发过程文档与辅助工具 | - |

## 环境要求与本机安装位置

| 软件 | 版本 | 本机路径 |
|------|------|----------|
| JDK | 21（项目编译目标 Java 8，Lombok 1.18.34 兼容 JDK 21） | `D:\DevTools\jdk-21` |
| Maven | 3.9.9 | `D:\DevTools\maven-3.9.9`（本地仓库 `D:\DevTools\maven-repo`） |
| MySQL | 8.0.40 | `D:\DevTools\mysql-8.0.40`（配置 `my.ini`） |
| Redis | 5.0.14.1 | `D:\DevTools\redis-5.0.14.1` |
| Nginx | 1.20.2 | `D:\DevTools\nginx-1.20.2`（`html/sky` 为管理端静态资源，`conf/nginx.conf` 已配置反代） |
| Node.js | 18+（本机 v22） | `D:\node` |

> 用户级环境变量已配置 `JAVA_HOME`、`MAVEN_HOME` 及上述软件 `bin` 目录到 `PATH`。

## 快速开始

### 1. 数据库

- MySQL 端口 3306，账号 `root`，密码 `123456`，库 `sky_take_out`
- 建表与种子数据（14 张表）：

```bash
mysql -h 127.0.0.1 -u root -p123456 --default-character-set=utf8mb4 < backEnd/sky_take_out.sql
mysql -h 127.0.0.1 -u root -p123456 --default-character-set=utf8mb4 sky_take_out < backEnd/sky-server/src/main/resources/db/m21-pickup-verify-migration.sql
mysql -h 127.0.0.1 -u root -p123456 --default-character-set=utf8mb4 sky_take_out < backEnd/sky-server/src/main/resources/db/m22-fresh-pickup-docking.sql
```

- 管理端账号需在 `employee` 表中存在（原 SQL 未含种子账号时补一条）：

```sql
INSERT INTO employee (name, username, password, phone, sex, id_number, status, create_time, update_time, create_user, update_user)
VALUES ('管理员', 'admin', 'e10adc3949ba59abbe56e057f20f883e', '13800138000', '1', '110101199001011234', 1, NOW(), NOW(), 1, 1);
```

### 2. 启动 MySQL 与 Redis

```bash
# MySQL（配置见 D:\DevTools\mysql-8.0.40\my.ini）
D:\DevTools\mysql-8.0.40\bin\mysqld.exe --defaults-file=D:/DevTools/mysql-8.0.40/my.ini --console

# Redis
D:\DevTools\redis-5.0.14.1\redis-server.exe D:\DevTools\redis-5.0.14.1\redis.windows.conf
```

### 3. 启动后端（8080）

```bash
cd backEnd
mvn clean package -DskipTests
java -jar sky-server/target/sky-server-1.0-SNAPSHOT.jar
```

- 接口文档：http://localhost:8080/doc.html

### 4. 启动用户端 H5（5174）

```bash
cd front
npm install
npm run dev:h5 -- --port 5174
```

- `front/vite.config.js` 中 `port: 5173` + `strictPort: true`；若 5173 被占用，用 `--port` 指定其他端口。
- 前端接口地址在 `front/api/config.js` 的 `DEV_BASE_URL`（默认 `http://localhost:8080`）。
- 微信小程序构建：`npm run dev:mp-weixin` / `npm run build:mp-weixin`。

### 5. 启动管理端（Nginx 80）

```bash
cd D:\DevTools\nginx-1.20.2
nginx.exe -t
nginx.exe            # 修改配置后：nginx.exe -s reload
```

- 访问 http://localhost/
- Nginx 配置：`location /api/` 反代到 `http://localhost:8080/admin/`，`location /ws/` 反代到后端 WebSocket；`html/sky` 为管理端构建产物（仓库源文件在 `backEnd/Web/nginx-1.20.2/html/sky`）。

## 默认配置（dev）

| 项 | 值 | 说明 |
|----|-----|------|
| 管理端账号 | `admin` / `123456` | 密码 MD5 存储 |
| 用户端登录 | 微信模拟登录（`sky.wechat.mock-login: true`） | 本地联调开关，生产需关闭 |
| 数据库 | `root` / `123456`，库 `sky_take_out` | 见 `backEnd/sky-server/src/main/resources/application-dev.yml` |
| Redis | `localhost:6379` | 同上 |
| 后端端口 | `8080` | `application.yml` |

## 已清理模块

以下目录已移除（备份见 `D:\DevTools\_cleanup_backup_20261215.zip`）：

- `front-admin/`：旧 Vue3 管理端，不是当前使用的管理端
- `front-merchant/`、`front-partner/`：未接通后端的商家端 / 自提点端
- `front/pages/points/`：未注册路由的死页面
- `scripts/smoke.sh`：面向旧 3001 端口契约的失效冒烟脚本
