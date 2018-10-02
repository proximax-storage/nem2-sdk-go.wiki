## Generates new Keypair. ##

```go
package main

import (
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/crypto"
)

func main() {

	KeyPair, _ := crypto.NewRandomKeyPair()

	fmt.Printf("PublicKey:\t%x\n",KeyPair.PublicKey.Raw)
	fmt.Printf("PrivateKey:\t%x",KeyPair.PrivateKey.Raw)
}

```
## Create an Address from a given public key.
* The Address structure describes an public Address, NetworkType.
* first param - A a public key in hex.
* second param - A NetworkType:
  * MainNet = Main net network.
  * TestNet = Test net network.
  * Mijin = Mijin net network.
  * MijinTest= Mijin test net network.
* Return - A Account struct
```go
import (
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
)

func main() {
	pk := "04dd376196603c44a19fd500492e5de12de9ed353de070a788cb21f210645613"

	Address, _ := sdk.NewAddressFromPublicKey(pk, sdk.MijinTest)

	fmt.Printf("Address:\t\t%v\n",Address.Address)
	fmt.Printf("NetworkType:\t%v",Address.Type)
}
```
***
