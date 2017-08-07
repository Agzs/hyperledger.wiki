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
* checkAndEnableProfiling函数，检查FABRIC_CA_CLIENT_PROFILE_MODE环境变量，如果设置为“cpu”，则启用cpu分析; 如果将其设置为“heap”，则会启用堆分析
### fabric-ca-server
含有server的config.go、init.go、main.go、start.go，还有个Apache v2.0 的license文件，**干啥用的？**
* config.go <br>
定义了一些server端使用的变量、配置信息说明、初始化配置文件的函数configInit()和createDefaultConfigFile()、获取CA的函数getCAName（）。
* init.go <br>
server端初始化配置、初始化指令、执行指令。
* main.go <br>
基本上同client的main.go功能相同，只不过操作对象是server，此外该文件还含有一个getServer()函数，为init和start命令获取服务器。
* start.go <br>
初始化并启动server。

## 3. docker包
含有两个docker-compose.yml文件，一个是样例，一个用来运行服务器。另外含有README.md文件，介绍使用方法。
* examples/client-server-flow下docker-compose.yml，此示例通用客户端和服务器流。
* 服务器目录包含一个docker-compose.yml文件来运行fabric-ca-server。

## 4. doc包
含有
*   <br>

## 5. images包

*   <br>

## 6. lib包

*   <br>

## 7. release_notes包

*   <br>

## 8. scripts包

*   <br>

## 9. swagger包

*   <br>

## 10. testdata包

*   <br>

## 11. util包

*   <br>

## 12. vendor包

*   <br>

## 13. 其他文件

* Makefile文件 <br>
*   <br>
