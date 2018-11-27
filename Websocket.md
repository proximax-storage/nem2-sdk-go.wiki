**WebSockets make possible receiving notifications when a transaction or event occurs in the blockchain.
The notification is received in real time without having to poll the API waiting for a reply.**

### Subscribe block
The block channel notifies for every new block. The message contains the block information.
````go
package main

import (
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
)

const	baseUrl     = "http://localhost:3000"

func main() {

        // timeout in milliseconds
	// 5000 ms = 5 seconds
        ws, err := sdk.NewConnectWs(baseUrl, 5000)
	if err != nil {
		panic(err)
	}

	fmt.Println("websocket negotiated uid:", ws.Uid)
	d, _ := ws.Subscribe.Block()

	for {
		data := <-d.ChIn
		ch := data.(*sdk.BlockInfo)
		fmt.Printf("Block received with height: %v \n", ch.Height)
	}
}
````
### Subscribe confirmedAdded
The confirmedAdded channel notifies when a transaction related to an address is included in a block. The message contains the transaction.
````go
const (
	baseUrl     = "http://localhost:3000"
	networkType = sdk.MijinTest
	privateKey  = "24CEC4F2DD1A28EBB2C0CF6D4D181BA2C0F1E215C42B9059EEFB65B1FAEE1B99"
)

acc, err := sdk.NewAccount(privateKey, networkType)
b, _ := ws.Subscribe.ConfirmedAdded(acc.Address.Address)
go func() {
	for {
		data := <-b.ChIn
		ch := data.(sdk.Transaction)
		fmt.Printf("ConfirmedAdded Tx Hash: %v \n", ch.GetAbstractTransaction().Hash)
		//b.Unsubscribe()
		fmt.Println("Successful transfer!")
	}
}()
````
### Subscribe unconfirmedAdded
The UnconfirmedAdded channel notifies when a transaction related to an address is in unconfirmed state and waiting to be included in a block. The message contains the transaction.
````go
a, _ := ws.Subscribe.UnconfirmedAdded(acc.Address.Address)
go func() {
	for {
		data := <-a.ChIn
		ch := data.(sdk.Transaction)
		fmt.Printf("UnconfirmedAdded Tx Hash: %v \n", ch.GetAbstractTransaction().Hash)
		//a.Unsubscribe()
	}
}()
````
### Subscribe partialAdded
The partialAdded channel notifies when an aggregate bonded transaction related to an address is in partial state and waiting to have all required cosigners. The message contains a transaction.
````go
j, _ := ws.Subscribe.PartialAdded(acc.Address.Address)
go func() {
	for {
		data := <-j.ChIn
		ch := data.(sdk.Transaction)
		fmt.Printf("PartialAdded Tx Hash: %v \n", ch.GetAbstractTransaction().Hash)
		//a.Unsubscribe()
	}
}()
````
### Subscribe partialRemoved
The partialRemoved channel notifies when a transaction related to an address was in partial state but not anymore. The message contains the transaction hash.
````go
a, _ := ws.Subscribe.PartialRemoved(acc.Address.Address)
go func() {
	for {
		data := <-a.ChIn
		ch := data.(sdk.SubscribePartialRemoved)
		fmt.Printf("PartialRemoved Tx Hash: %v \n", ch.Meta.Hash)
		//a.Unsubscribe()
	}
}()
````
### Subscribe cosignature
The partialRemoved channel notifies when a cosignature signed transaction related to an address is added to an aggregate bonded transaction with partial state. The message contains the cosignature signed transaction.
````go
j, _ := ws.Subscribe.Cosignature(acc.Address.Address)
go func() {
	for {
		data := <-j.ChIn
		ch := data.(sdk.SignerInfo)
		fmt.Printf("Cosignature PublicKey: %v \n", ch.Signer)
		fmt.Printf("Cosignature Tx Hash: %v \n", ch.ParentHash)
		//a.Unsubscribe()
	}
}()
````
### Subscribe status
The status channel notifies when a transaction related to an address rises an error. The message contains the error message and the transaction hash.
````go
c, _ := ws.Subscribe.Status(acc.Address.Address)
 go func() {
	for {
		data := <-c.ChIn
		ch := data.(sdk.StatusInfo)
		//c.Unsubscribe()
		fmt.Printf("Status: %v \n", ch.Status)
		fmt.Printf("Status: %v \n", ch.Hash)
		//panic(fmt.Sprint("Status: ", ch.Status))
	}
}()
````