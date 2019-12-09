## 安装依赖环境
### 1.安装mysql，版本>=5.6，导入代码跟目录下的install_db_script对应release版本脚本
### 2.安装redis，使用standalone模式部署即可
### 3.安装Openresty
#### 3.1 安装Openresty依赖环境
- centos平台

`yum install pcre-devel openssl-devel gcc`

_注意事项： 如果不能访问外网的话，请配置yum repo源！_

- macosx平台

```brew update```

```brew install pcre openssl```

#### 3.2 安装Openresty 

##### 方法1: 编译安装

- openresty官方下载tar包，建议openresty-1.11.2.3版本及以上版本

`wget https://openresty.org/download/openresty-1.11.2.3.tar.gz`

- 解压并进入到目录

`tar -xzvf openresty-VERSION.tar.gz`

`cd openresty-VERSION/`

- configuration

1. macosx平台


```
./configure --prefix=/usr/local/openresty/ \
--with-cc-opt="-I/usr/local/opt/openssl/include/ -I/usr/local/opt/pcre/include/" \
--with-ld-opt="-L/usr/local/opt/openssl/lib/ -L/usr/local/opt/pcre/lib/" \
--with-luajit \
--without-http_redis2_module \
--with-http_iconv_module \
--with-pcre-jit \
--with-ipv6 \
--with-http_realip_module \
--with-http_ssl_module \
--with-http_stub_status_module \
--with-http_v2_module
```

2. centos平台

```
./configure --prefix=/usr/local/openresty/ \
--with-luajit \
--without-http_redis2_module \
--with-http_iconv_module \
--with-pcre-jit \
--with-ipv6 \
--with-http_realip_module \
--with-http_ssl_module \
--with-http_stub_status_module \
--with-http_v2_module
```


- make install

`make `

`make install`

- 设置soft link

```
ln -s /usr/local/openresty/bin/resty /usr/local/bin/resty
ln -s /usr/local/openresty/bin/openresty /usr/local/bin/openresty
ln -s /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx
```


##### 方法2: yum安装(centos平台)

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


##### 测试安装

```
nginx -v
resty -v
openresty -v
```

#### 3.3 安装luafilesystem


- 方法1:采用luarocks方式安装（优先推荐）

**Luarocks is lua package management tool just like maven for java.**

1. Download luarocks 2.4.4(version < 3.0.0) 下载地址： https://github.com/luarocks/luarocks/wiki/Release-history

`wget https://luarocks.org/releases/luarocks-2.4.4.tar.gz`

2. 解压并进入luarocks目录

```
tar -zxvf luarocks-2.4.4.tar.gz
cd luarocks-2.4.4/
```

3. configuration

```
./configure --prefix="/usr/local/openresty/luajit" \
--with-lua="/usr/local/openresty/luajit" \
--lua-suffix=jit \
--with-lua-include="/usr/local/openresty/luajit/include/luajit-2.1" \
--with-lua-lib="/usr/local/openresty/luajit/lib/"
```
4. build and install

```
make build
make install
```

5.设置soft link

`ln -s /usr/local/openresty/luajit/bin/luarocks /usr/local/bin/luarocks`

6. 测试Luarocks安装

`luarocks`

7. 通过luarocks安装 luafilesystem

`luarocks install luafilesystem`

8. 测试luafilesystem安装

`resty -e "require 'lfs' "`


- 方法2: 源码编译安装

1. 下载luafilesystem发布版本源码[luafilesystem发布版本列表](https://github.com/keplerproject/luafilesystem/releases)
2. 修改config文件中lua目录为openresty luajit相关目录,即下面中的PREFIX变量值

```
# Installation directories

# Default installation prefix
PREFIX=/usr/local

# System's libraries directory (where binary libraries are installed)
LUA_LIBDIR= $(PREFIX)/lib/lua/5.1

# Lua includes directory
LUA_INC += -I$(PREFIX)/include
LUA_INC += -I/usr/include/lua5.1

# OS dependent
LIB_OPTION= -shared #for Linux
#LIB_OPTION= -bundle -undefined dynamic_lookup #for MacOS X

LIBNAME= $T.so.$V

# Compilation directives
WARN= -O2 -Wall -fPIC -W -Waggregate-return -Wcast-align -Wmissing-prototypes -Wnested-externs -Wshadow -Wwrite-strings -pedantic
INCS= $(LUA_INC)
CFLAGS= $(WARN) $(INCS)
CC= gcc

# $Id: config,v 1.21 2007/10/27 22:42:32 carregal Exp $

```

3. make && make install
4. 测试是否安装成功 `resty -e "require 'lfs' "`

## 安装NgRouter

安装NgRouter非常简单，下载源码采用编译安装：

- 安装网关Gateway

`make install`

-安装网关控制服务端Admin

`make install-admin`




 






