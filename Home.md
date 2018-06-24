
# encryptor_rsa
`import "github.com/mrvine/encryptor-rsa"`

* [Overview](#pkg-overview)
* [Index](#pkg-index)
* [Subdirectories](#pkg-subdirectories)

## <a name="pkg-overview">Overview</a>



## <a name="pkg-index">Index</a>
* [Constants](#pkg-constants)
* [func GetKeyLengthString() string](#GetKeyLengthString)
* [func GetKeyLengths() []int](#GetKeyLengths)
* [func IsValidKeyLength(keyLength int) bool](#IsValidKeyLength)
* [type RsaEncryptor](#RsaEncryptor)
  * [func Init() (e RsaEncryptor, err error)](#Init)
  * [func InitEmpty() RsaEncryptor](#InitEmpty)
  * [func InitEmptyWithPassword(password string) RsaEncryptor](#InitEmptyWithPassword)
  * [func InitWithKeyLength(keyLength int) (e RsaEncryptor, err error)](#InitWithKeyLength)
  * [func InitWithPassword(keyLength int, password string) (e RsaEncryptor, err error)](#InitWithPassword)
  * [func (e *RsaEncryptor) Decrypt(encryptedData string) (string, error)](#RsaEncryptor.Decrypt)
  * [func (e *RsaEncryptor) DecryptBytes(encrypted []byte) ([]byte, error)](#RsaEncryptor.DecryptBytes)
  * [func (e *RsaEncryptor) Encrypt(plain string) (string, error)](#RsaEncryptor.Encrypt)
  * [func (e *RsaEncryptor) EncryptBytes(plain []byte) ([]byte, error)](#RsaEncryptor.EncryptBytes)
  * [func (e *RsaEncryptor) GetPrivateKeyAsPem() (p string, err error)](#RsaEncryptor.GetPrivateKeyAsPem)
  * [func (e *RsaEncryptor) GetPublicKeyAsPem() (string, error)](#RsaEncryptor.GetPublicKeyAsPem)
  * [func (e *RsaEncryptor) SavePrivateKeyInPem(filePath string) error](#RsaEncryptor.SavePrivateKeyInPem)
  * [func (e *RsaEncryptor) SavePublicKeyInPem(filePath string) error](#RsaEncryptor.SavePublicKeyInPem)
  * [func (e *RsaEncryptor) SetPrivateKeyFromPem(privateKeyString string) (err error)](#RsaEncryptor.SetPrivateKeyFromPem)
  * [func (e *RsaEncryptor) SetPublicKeyFromPem(publicKeyString string) error](#RsaEncryptor.SetPublicKeyFromPem)


#### <a name="pkg-files">Package files</a>
[rsa.go](/src/target/rsa.go) [serialization-pem.go](/src/target/serialization-pem.go) [utils.go](/src/target/utils.go) 


## <a name="pkg-constants">Constants</a>
``` go
const (
    DefaultKeyLength = 2048
)
```



## <a name="GetKeyLengthString">func</a> [GetKeyLengthString](/src/target/rsa.go?s=3448:3480#L143)
``` go
func GetKeyLengthString() string
```
GetKeyLengthString allows to get string with
available key lengths.



## <a name="GetKeyLengths">func</a> [GetKeyLengths](/src/target/rsa.go?s=3324:3350#L137)
``` go
func GetKeyLengths() []int
```
GetKeyLength allows to get slice with available
key lengths.



## <a name="IsValidKeyLength">func</a> [IsValidKeyLength](/src/target/rsa.go?s=3722:3763#L152)
``` go
func IsValidKeyLength(keyLength int) bool
```
IsValidKeyLength allows to check if specified
key length is a valid key length for current version
of library.




## <a name="RsaEncryptor">type</a> [RsaEncryptor](/src/target/rsa.go?s=298:398#L23)
``` go
type RsaEncryptor struct {
    PrivateKey rsa.PrivateKey
    PublicKey  rsa.PublicKey
    Password   string
}
```
RsaEncryptor allows to easily use
RSA encryption algorithm







### <a name="Init">func</a> [Init](/src/target/rsa.go?s=516:555#L31)
``` go
func Init() (e RsaEncryptor, err error)
```
Init initializes RsaEncryptor with default key length,
empty password and just generated public/private keys.


### <a name="InitEmpty">func</a> [InitEmpty](/src/target/rsa.go?s=1327:1356#L60)
``` go
func InitEmpty() RsaEncryptor
```
InitWithPassword initializes RsaEncryptor with nothing


### <a name="InitEmptyWithPassword">func</a> [InitEmptyWithPassword](/src/target/rsa.go?s=1494:1550#L66)
``` go
func InitEmptyWithPassword(password string) RsaEncryptor
```
InitEmptyWithPassword initializes RsaEncryptor only with
specified password (without keys generation).


### <a name="InitWithKeyLength">func</a> [InitWithKeyLength](/src/target/rsa.go?s=736:801#L37)
``` go
func InitWithKeyLength(keyLength int) (e RsaEncryptor, err error)
```
InitWithKeyLength initializes RsaEncryptor with specified
key length, empty password and just generated public/private keys.


### <a name="InitWithPassword">func</a> [InitWithPassword](/src/target/rsa.go?s=981:1062#L43)
``` go
func InitWithPassword(keyLength int, password string) (e RsaEncryptor, err error)
```
InitWithPassword initializes RsaEncryptor with specified
key length, specified password and just generated public/private keys.





### <a name="RsaEncryptor.Decrypt">func</a> (\*RsaEncryptor) [Decrypt](/src/target/rsa.go?s=2533:2601#L105)
``` go
func (e *RsaEncryptor) Decrypt(encryptedData string) (string, error)
```
Decrypt allows to decrypt plain string using current
private key. If private key is not set - error will be produced.
If private key was encrypted, but password is not set - error
will be produced.




### <a name="RsaEncryptor.DecryptBytes">func</a> (\*RsaEncryptor) [DecryptBytes](/src/target/rsa.go?s=2987:3056#L119)
``` go
func (e *RsaEncryptor) DecryptBytes(encrypted []byte) ([]byte, error)
```
DecryptBytes allows to decrypt plain string using current
private key. If private key is not set - error will be produced.
If private key was encrypted, but password is not set - error
will be produced.




### <a name="RsaEncryptor.Encrypt">func</a> (\*RsaEncryptor) [Encrypt](/src/target/rsa.go?s=1719:1779#L72)
``` go
func (e *RsaEncryptor) Encrypt(plain string) (string, error)
```
Encrypt allows to encrypt plain string using current
public key. If public key is not set - error will be produced.




### <a name="RsaEncryptor.EncryptBytes">func</a> (\*RsaEncryptor) [EncryptBytes](/src/target/rsa.go?s=2068:2133#L84)
``` go
func (e *RsaEncryptor) EncryptBytes(plain []byte) ([]byte, error)
```
EncryptBytes allows to encrypt plain bytes using current
public key. If public key is not set - error will be produced.




### <a name="RsaEncryptor.GetPrivateKeyAsPem">func</a> (\*RsaEncryptor) [GetPrivateKeyAsPem](/src/target/serialization-pem.go?s=1348:1413#L60)
``` go
func (e *RsaEncryptor) GetPrivateKeyAsPem() (p string, err error)
```
GetPrivateKeyAsPem allows to get private key in PEM-encoded string.
If e.Password is not empty - private key will be encrypted
via AES 256 CBC encryption algorithm, where key is e.Password.




### <a name="RsaEncryptor.GetPublicKeyAsPem">func</a> (\*RsaEncryptor) [GetPublicKeyAsPem](/src/target/serialization-pem.go?s=200:258#L13)
``` go
func (e *RsaEncryptor) GetPublicKeyAsPem() (string, error)
```
GetPublicKeyAsPem allows to get public key in PEM-encoded string




### <a name="RsaEncryptor.SavePrivateKeyInPem">func</a> (\*RsaEncryptor) [SavePrivateKeyInPem](/src/target/serialization-pem.go?s=3144:3209#L133)
``` go
func (e *RsaEncryptor) SavePrivateKeyInPem(filePath string) error
```
SavePrivateKeyInPem allows to save current private key to file.




### <a name="RsaEncryptor.SavePublicKeyInPem">func</a> (\*RsaEncryptor) [SavePublicKeyInPem](/src/target/serialization-pem.go?s=2895:2959#L122)
``` go
func (e *RsaEncryptor) SavePublicKeyInPem(filePath string) error
```
SavePublicKeyInPem allows to save current public key to file.




### <a name="RsaEncryptor.SetPrivateKeyFromPem">func</a> (\*RsaEncryptor) [SetPrivateKeyFromPem](/src/target/serialization-pem.go?s=1985:2065#L88)
``` go
func (e *RsaEncryptor) SetPrivateKeyFromPem(privateKeyString string) (err error)
```
SetPrivateKeyFromPem allows to set private key to current instance
of RsaEncryptor from PEM-encoded string. If private key was encrypted -
this method will try to decrypt via password from e.Password field.




### <a name="RsaEncryptor.SetPublicKeyFromPem">func</a> (\*RsaEncryptor) [SetPublicKeyFromPem](/src/target/serialization-pem.go?s=586:658#L31)
``` go
func (e *RsaEncryptor) SetPublicKeyFromPem(publicKeyString string) error
```
SetPublicKeyFromPem allows to set public key to current instance
of RsaEncryptor from PEM-encoded string.








- - -
Generated by [godoc2md](http://godoc.org/github.com/davecheney/godoc2md)
