fabric-ca：即原先fabric v0.6中的 membersrvc，现独立成一个新的项目。
## api包
* client.go <br>
定义了一些请求和相应的结构体，包括RegistrationRequest、RegistrationResponse、EnrollmentRequest、ReenrollmentRequest、RevocationRequest、GetTCertBatchRequest、GetTCertBatchResponse、GetCAInfoRequest、CSRInfo(Certificate Signing Request information)、Attribute。
* net.go <br>
包含一些结构体定义，这些结构体作用：在Fabric-ca客户端和fabric-ca服务器之间通过网络进行请求和响应。
## cmd包
### fabric-ca-client包
定义了一些client指令和指令配置文件，client指令主要有enroll、reenroll、register、revoke、getcacert；指令配置文件主要是定义了一些指令的用法及指令介绍。另外，该包含有main.go文件：
* 定义了rootCmd变量，rootCmd是Hyperledger Fabric CA客户端的基本命令；
* init初始化函数，进行client配置
* RunMain函数，fabric-ca-client主函数
* checkAndEnableProfiling函数，检查FABRIC_CA_CLIENT_PROFILE_MODE环境变量，如果设置为“cpu”，则启用cpu分析; 如果将其设置为“heap”，则会启用堆分析
### fabric-ca-server
*