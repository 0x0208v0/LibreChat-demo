# LibreChat-demo

LibreChat 官方仓库：https://github.com/danny-avila/LibreChat

## 如何启动项目？

### （✅必要）安装 docker

    1. 安装 1panel（到下面的链接，找到你当前系统对应的命令行，跟着提示下一步下一步下一步...）
    https://1panel.cn/docs/v2/installation/online_installation/#2
    
    2. 装好 1panel 后，输入下面的命令，一键卸载 1panel
    1pctl uninstall
    
    3. 此时 docker 不会被卸载，运行下面命令，如果输出版本则表示安装成功
    docker -v

### （✅必要）克隆项目

    git clone https://github.com/0x0208v0/LibreChat-demo.git

### （✅必要）启动容器

    # 启动 docker 容器
    docker-compose up -d 

### 最后

打开网页 - 注册 - 登陆，即可使用