# 🍃 Overleaf Community Edition (Docker Deploy)

**[English]** Fast, stable, and decoupled deployment of Overleaf CE using Docker and Cloudflare Tunnel.

**[中文]** 基于 Docker 和 Cloudflare Tunnel 的 Overleaf 社区版快速部署方案，稳定且低耦合。

---

## 🛠️ Prerequisites / 环境准备

Make sure Docker is installed on your Linux server.

确保你的 Linux 服务器已安装 Docker。

Bash

```
# Install Docker / 安装 Docker
curl -fsSL https://get.docker.com | bash

# Start Docker / 启动 Docker
sudo systemctl enable --now docker
```

---

## 🚀 Phase 1: Local Deployment / 本地部署

Start the service locally first.

首先在本地启动服务。

### 1. Clone & Start / 克隆并启动

Bash

```
git clone https://github.com/YourUsername/overleaf-deploy.git
cd overleaf-deploy

# Start containers / 启动容器
docker-compose up -d
```

### 2. Create Admin / 创建管理员

Wait 1 minute for initialization, then run:

等待 1 分钟服务初始化，然后运行：

Bash

```
docker exec -it sharelatex /bin/bash -c "cd /var/www/sharelatex; grunt user:create-admin --email=admin@example.com"
```

> 📋 **Tip:** Copy the URL generated in the terminal to set your password.
>
> 📋 **提示:** 复制终端生成的链接并在浏览器打开，以设置管理员密码。

**Visit / 访问:** `http://localhost:8081` (or your server IP:8081)

---

## 📧 Phase 2: Email Configuration / 邮箱配置 (Optional)

Required for user registration and password resets.

如果你需要用户注册或重置密码功能，请配置此项。

1. Edit config / 编辑配置: `nano docker-compose.yml`
    
2. Uncomment the **Email Config** section / 去掉 **Email Config** 部分的注释 (`#`).
    
3. **Crucial / 关键点**:
    
    - **User**: Your full email address.
        
    - **Password**: Use **App Password** or **Authorization Code** (NOT your login password).
        
    - _Using 163 Mail? Enable POP3/SMTP service in settings to get the Auth Code._
        
4. Restart / 重启生效:
    
    Bash
    
    ```
    docker-compose down
    docker-compose up -d
    ```
    

---

## 🌐 Phase 3: Public Access / 公网发布 (Optional)

Use **Cloudflare Tunnel** for secure external access without opening ports.

使用 Cloudflare Tunnel 进行内网穿透，无需公网 IP，安全稳定。

### 1. Install Cloudflared / 安装隧道工具

Run on your Linux server: / 在服务器上运行：

Bash

```
# Download & Install / 下载安装
curl -L --output cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared.deb
```

### 2. Connect Tunnel / 连接隧道

1. Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/) -> **Networks** -> **Tunnels** -> **Create a Tunnel**.
    
2. Copy the installation token (Mac/Linux). / 复制安装 Token。
    
3. Run on server: / 在服务器运行：
    
    Bash
    
    ```
    sudo cloudflared service install <YOUR_TOKEN_HERE>
    ```
    

### 3. Configure Domain / 配置域名 (Important!)

In Cloudflare Dashboard -> Tunnel -> **Public Hostname**:

在 Cloudflare 后台配置公网映射规则：

|**Field**|**Value / 填入值**|**Note / 备注**|
|---|---|---|
|**Subdomain**|`overleaf`|Your preferred prefix / 前缀|
|**Service**|`HTTP`|Protocol / 协议|
|**URL**|**`localhost:8081`**|**Must be localhost! / 必须填这个!**|

> ✅ **Done!** Access your Overleaf at `https://overleaf.your-domain.com`.
>
> ✅ **完成！** 现在可以通过公网域名访问了。
