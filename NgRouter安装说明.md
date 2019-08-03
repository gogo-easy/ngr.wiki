## 安装依赖环境
### 1.安装mysql，版本>=5.6，导入代码跟目录下的install_db_script对应release版本脚本
### 2.安装redis，使用standalone模式部署即可
### 3.安装Openresty
#### 3.1 安装Openresty依赖环境
- centos
`yum install pcre-devel openssl-devel gcc`
注意事项： 如果不能访问外网的话，请配置yum repo源

- macosx
`brew update`
`brew install pcre openssl`

#### 3.2 安装Openresty 
##### yum安装(centos)
- 配置yum仓库

`yum install yum-utils`
`yum-config-manager --add-repo https://openresty.org/package/rhel/openresty.repo`

- yum安装

`yum install openresty`
`yum install resty`

- 设置soft link

`ln -s /usr/local/openresty/bin/resty /usr/local/bin/resty`
`ln -s /usr/local/openresty/bin/openresty /usr/local/bin/openresty`
`ln -s /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx`










