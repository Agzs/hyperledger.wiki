fabric-ca：即原先fabric v0.6中的 membersrvc，现独立成一个新的项目。
## 1. api包
* client.go <br>
定义了一些请求和相应的结构体，包括RegistrationRequest、RegistrationResponse、EnrollmentRequest、ReenrollmentRequest、RevocationRequest、GetTCertBatchRequest、GetTCertBatchResponse、GetCAInfoRequest、CSRInfo(Certificate Signing Request information)、Attribute。
* net.go <br>
包含一些结构体定义，这些结构体作用：在Fabric-ca客户端和fabric-ca服务器之间通过网络进行请求和响应。

## 2. cmd包
### fabric-ca-client包
定义了一些client指令和指令配置文件，client指令主要有enroll、reenroll、register、revoke、getcacert；指令配置文件主要是定义了一些指令的用法及指令介绍。另外，该包含有main.go文件：
* 定义了rootCmd变量，rootCmd是Hyperledger Fabric CA客户端的基本命令；
* init初始化函数，进行client配置
* RunMain函数，fabric-ca-client主函数
* checkAndEnableProfiling函数，检查FABRIC_CA_CLIENT_PROFILE_MODE环境变量，如果设置为“cpu”，则启用cpu分析; 如果将其设置为“heap”，则会启用堆分析<br>
**`Fabric CA Client`**<br>
   1. `Enrolling the bootstrap identity`<br>
   2. `Registering a new identity`<br>
   3. `Enrolling a peer identity`<br>
   4. `Reenrolling an identity`<br>
   5. `Revoking a certificate or identity`<br>
   6. `Enabling TLS`<br>
   7. `Contact specific CA instance`<br>
### fabric-ca-server
含有server的config.go、init.go、main.go、start.go，还有个Apache v2.0 的license文件，Apache 2 许可文件。
* config.go <br>
定义了一些server端使用的变量、配置信息说明、初始化配置文件的函数configInit()和createDefaultConfigFile()、获取CA的函数getCAName（）。
* init.go <br>
server端初始化配置、初始化指令、执行指令。
* main.go <br>
基本上同client的main.go功能相同，只不过操作对象是server，此外该文件还含有一个getServer()函数，为init和start命令获取服务器。
* start.go <br>
初始化并启动server。<br>
**`Fabric CA Server`**<br>
   1. `Initializing the server`<br>
   2. `Starting the server`<br>
   3. `Configuring the database`<br>
   4. `Configuring LDAP`<br>
   5. `Setting up a cluster`<br>
   6. `Setting up multiple CAs`<br>
   7. `Enrolling an intermediate CA`<br>

## 3. docker包
含有两个docker-compose.yml文件，一个是样例，一个用来运行服务器。另外含有README.md文件，介绍使用方法。
* examples/client-server-flow下docker-compose.yml，此示例通用客户端和服务器流。
* 服务器目录包含一个docker-compose.yml文件来运行fabric-ca-server。

## 4. docs包
含有一些css、html文件，以及一些说明文档。
* users-guide.rst <br>
这个文档很重要，详细的介绍了fabric-ca的安装配置、使用。

## 5. images包
含有一个fabric-ca-fvt目录，一些跟 Docker 镜像生成相关的配置和脚本。主要包括各个镜像的 Dockerfile.in 文件。这些文件是生成 Dockerfile 的模板。**不过还没看懂是干嘛用的？**

## 6. lib包，特别重要
包含了dbutil、ldap、spi、tcert、tls包，以及一些ca、client、server的配置、链接、处理异常的文件。
* dbutil包 <br>
* ldap包 <br>
* spi包 <br>
* tcert包 <br>
* tls包 <br>
* ca <br>
* client <br>
* server <br>

## 7. release_notes包

*   <br>

## 8. scripts包

*   <br>

## 9. swagger包

*   <br>

## 10. testdata包

*   <br>

## 11. util包

* mocks目录 <br>
该目录下只有bccsp.go文件，模仿fabric/bccsp，区块链加密服务提供者（Blockchain Crypto Service Provider），提供一些密码学相关操作的实现，包括 Hash、签名、校验、加解密等。
* 其他文件 <br>
args.go：
csp.go：
flag.go：
struct.go：
util.go：

## 12. vendor包
管理包依赖<br>
查找依赖包路径的解决方案如下：<br>
* 当前包下的vendor目录。 <br>
* 向上级目录查找，直到找到src下的vendor目录。 <br>
* 在GOPATH下面查找依赖包。 <br>
* 在GOROOT目录下查找 <br>

## 13. 其他文件
根目录下的一些文件，包括一些说明文档、安装需求说明、License 信息文件等
* Makefile文件 <br>
builds all targets and runs all tests/checks，执行测试、格式检查、安装依赖、生成镜像等操作。
* README.md文件 <br>
开发者帮助文档，项目的说明文件，包括一些有用的链接等。
* docker-env.mk <br>
被 Makefile 引用，生成 Docker 镜像时的环境变量。
* git 相关文件 <br>
 .gitignore：git 代码管理时候忽略的文件和目录，包括 build 和 bin 等中间生成路径。<br>
 .gitreview：使用 git review 时候的配置，带有项目的仓库地址信息。<br>
