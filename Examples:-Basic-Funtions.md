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