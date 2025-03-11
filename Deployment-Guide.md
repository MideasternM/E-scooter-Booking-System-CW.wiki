# E-Scooter Booking System 部署指南
当前开发并未全部完成，仅仅为模拟的部署指南
## 目录
1. [系统要求](#系统要求)
2. [环境准备](#环境准备)
3. [后端部署](#后端部署)
4. [前端部署](#前端部署)
5. [数据库配置](#数据库配置)
6. [服务器配置](#服务器配置)
7. [监控和维护](#监控和维护)
8. [故障排除](#故障排除)

## 系统要求

### 硬件要求
- CPU: 至少2核
- 内存: 最小4GB，推荐8GB
- 存储: 最小20GB可用空间
- 网络: 稳定的网络连接，带宽至少10Mbps

### 软件要求
- Java Development Kit (JDK) 17或更高版本
- Node.js 16.x或更高版本
- MySQL 8.0或更高版本
- Maven 3.8或更高版本
- Git
- Nginx (用于反向代理)

## 环境准备

### 1. 安装JDK
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install openjdk-17-jdk

# 验证安装
java -version
```

### 2. 安装Node.js
```bash
# 使用nvm安装Node.js
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
source ~/.bashrc
nvm install 16
nvm use 16

# 验证安装
node -v
npm -v
```

### 3. 安装MySQL
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install mysql-server

# 启动MySQL服务
sudo systemctl start mysql
sudo systemctl enable mysql

# 配置安全设置
sudo mysql_secure_installation
```

### 4. 安装Maven
```bash
sudo apt install maven

# 验证安装
mvn -version
```

## 后端部署

### 1. 克隆项目
```bash
git clone https://github.com/your-repo/e-scooter-booking-system.git
cd e-scooter-booking-system/backend
```

### 2. 配置应用属性
编辑 `src/main/resources/application.properties`:
```properties
# 数据库配置
spring.datasource.url=jdbc:mysql://localhost:3306/e_scooter_db?useSSL=false
spring.datasource.username=your_username
spring.datasource.password=your_password

# JPA配置
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

# 服务器配置
server.port=8080
```

### 3. 构建项目
```bash
mvn clean package -DskipTests
```

### 4. 运行应用
```bash
# 开发环境
mvn spring-boot:run

# 生产环境
java -jar target/e-scooter-booking-system-0.0.1-SNAPSHOT.jar
```

### 5. 设置系统服务
创建服务文件 `/etc/systemd/system/escooter-backend.service`:
```ini
[Unit]
Description=E-Scooter Booking System Backend
After=network.target

[Service]
User=escooter
ExecStart=/usr/bin/java -jar /path/to/your/application.jar
SuccessExitStatus=143
TimeoutStopSec=10
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
# 启动服务
sudo systemctl start escooter-backend
sudo systemctl enable escooter-backend