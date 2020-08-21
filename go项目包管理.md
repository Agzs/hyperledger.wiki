Govendor也是之前很长一段时间Hyperledger Fabric所采用的依赖管理工具

dep当时已经成为Go的官方包管理工具的一个候选者，在1.2版本中，Fabric开始采用dep作为依赖管理工具。

但是在与此同时出现了vgo, 随着go v1.11的出现，vgo又更名为go modules。

现在Fabric主项目采用的是dep，而fabric ca项目不知道是因为进度缓慢还是考虑到go modules会发布，还在采用govendor进行包管理。

vgo采用go.mod文件来追踪依赖，而不是dep的Gopkg.lock和Gopkg.toml文件。

具体内容，详见以下内容：

[fabric与dep](https://www.xuanzhangjiong.top/2019/01/15/Fabric%E4%B8%8Edep/)

[Golang依赖管理之dep](https://www.xuanzhangjiong.top/2019/01/27/Golang%E4%BE%9D%E8%B5%96%E7%AE%A1%E7%90%86%E4%B9%8Bdep/)

