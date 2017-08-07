# 1、api/client.go
引用cloudflare/cfssl/csr包，这个包是CloudFlare's PKI toolkit；
引用fabric-ca/lib/tcert，这个包是Transaction Certificate (TCert), 当在hyperledger fabric区块链上进行交易时，保证匿名性和不可追踪性。
定义以下结构体：
## 1）RegistrationRequest，注册一个新的身份的请求
### 成员变量：
    Name（身份标识）
    Type（身份类型）
    Secret（注册时提供的身份信息，该字段可省略）
    MaxEnrollments（用户可重复登记次数的最大登记个数，该字段可省略）
    Affiliation（身份的从属关系，该字段可省略）
    Attributes（属性，该字段可省略） 结构体数组，定义参考（10）
    CAName（CA的名称，该字段可省略）
## 2) RegistrationResponse，注册响应
### 成员变量：
    Secret（身份信息） //注册成功后会反馈该信息
## 3）EnrollmentRequest，登记一个身份的请求
### 成员变量：
    Name（要注册的标识名）
    Secret（注册返回的secret，该字段可省略）
    Profile（配置文件是在颁发证书时使用的签名配置文件的名称，该字段可省略）
    Label（使用HSM操作的标签，该字段可省略）  HSM 高速存储器？
    CSR（Certificate Signing Request info，证书签名请求信息，该字段可省略），结构体指针，定义参考(9)
    CAName（想要连接的CA的名称，该字段可省略）
## 4）ReenrollmentRequest，重新注册一个身份的请求，用于在证书即将过期时更新证书
### 成员变量：
    Profile（配置文件是在颁发证书时使用的签名配置文件的名称，该字段可省略）
    Label（使用HSM操作的标签，该字段可省略）  HSM 高速存储器？
    CSR（Certificate Signing Request info，证书签名请求信息，该字段可省略）
    CAName（想要连接的CA的名称，该字段可省略）	
## 5）RevocationRequest，单一的证书或身份相关的所有证书撤销请求。
要撤销单个证书，必须设置Serial和AKI字段; 否则，要撤消所有证书和与注册ID相关联的身份，Name字段必须设置为现有的注册ID。RevocationRequest只能由具有“hf.Revoker”属性的用户执行。
### 成员变量：
    Name（想要撤销证书的用户名称，该字段可省略）
    Serial（要撤销的证书的序列号，该字段可省略）
    AKI（将要被撤销证书的AKI(Authority Key Identifier)，该字段可省略）
    Reason（撤销证书的原因，该字段可省略）默认值为0，其他有效值参考 https://godoc.org/golang.org/x/crypto/ocsp
    CAName（想要连接的CA的名称，该字段可省略）	
## 6）GetTCertBatchRequest
// GetTCertBatchRequest is input provided to identity.GetTCertBatch
type GetTCertBatchRequest struct {
	// Number of TCerts in the batch.
	Count int `json:"count"`
	// The attribute names whose names and values are to be sealed in the issued TCerts.
	AttrNames []string `json:"attr_names,omitempty"`
	// EncryptAttrs denotes whether to encrypt attribute values or not.
	// When set to true, each issued TCert in the batch will contain encrypted attribute values.
	EncryptAttrs bool `json:"encrypt_attrs,omitempty"`
	// Certificate Validity Period.  If specified, the value used
	// is the minimum of this value and the configured validity period
	// of the TCert manager.
	ValidityPeriod time.Duration `json:"validity_period,omitempty"`
	// The pre-key to be used for key derivation.
	PreKey string `json:"prekey"`
	// DisableKeyDerivation if true disables key derivation so that a TCert is not
	// cryptographically related to an ECert.  This may be necessary when using an
	// HSM which does not support the TCert's key derivation function.
	DisableKeyDerivation bool `json:"disable_kdf,omitempty"`
	// CAName is the name of the CA to connect to
	CAName string `json:"caname,omitempty" skip:"true"`
}
## 7）GetTCertBatchResponse
// GetTCertBatchResponse is the return value of identity.GetTCertBatch
type GetTCertBatchResponse struct {
	tcert.GetBatchResponse
}
## 8）GetCAInfoRequest
// GetCAInfoRequest is request to get generic CA information
type GetCAInfoRequest struct {
	CAName string `json:"caname,omitempty" skip:"true"`
}
## 9）CSRInfo
// CSRInfo is Certificate Signing Request information
type CSRInfo struct {
	CN           string               `json:"CN"`
	Names        []csr.Name           `json:"names,omitempty"`
	Hosts        []string             `json:"hosts,omitempty"`
	KeyRequest   *csr.BasicKeyRequest `json:"key,omitempty"`
	CA           *csr.CAConfig        `json:"ca,omitempty"`
	SerialNumber string               `json:"serial_number,omitempty"`
}
## 10）Attribute
// Attribute is a name and value pair
type Attribute struct {
	Name  string `json:"name"`
	Value string `json:"value"`
}

	
	
