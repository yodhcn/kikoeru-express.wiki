### 1. 下载/编辑 Clash 配置文件
一般的机场都会提供 Clash 托管配置链接，将这个链接用浏览器打开，另存为 **config.yaml**，如果机场没有提供 Clash 的配置链接，可以参考这个 [配置模板](https://github.com/Hackl0us/SS-Rule-Snippet/blob/master/LAZY_RULES/clash.yaml) 手动编辑配置文件

### 2. 上传 Clash 配置文件到 NAS

### 3. 下载 Clash 镜像

### 4. 挂载数据卷
将本机的配置文件映射到容器中，参考 [Run-clash-in-docker](https://github.com/Dreamacro/clash/wiki/Run-clash-in-docker)，容器中配置文件的路径为 **/root/.config/clash/config.yaml**

### 5. 映射端口
要映射哪些端口取决于 **config.yaml** 配置文件，在你的电脑上，用记事本就可以打开它（右键->打开方式->记事本）

在你的配置文件中应包含以下几个配置项:

```
# HTTP 代理端口
port: 7890 

# SOCKS5 代理端口
socks-port: 7891 

# Linux 和 macOS 的 redir 代理端口
redir-port: 7892 

# Clash 的 RESTful API
external-controller: '0.0.0.0:9090'
```

你可以只映射你需要的端口，在本例中我们只映射了 **7890**（HTTP 代理端口）& **9090**（Clash 的 RESTful API）


