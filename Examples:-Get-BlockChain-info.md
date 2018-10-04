### Get BlockInfo for a given block height.
  * Param height - Block height
```go
package main

import (
	"encoding/json"
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
	"golang.org/x/net/context"
	"math/big"
)

// Simple Blockchain API request
func main() {

	conf, err := sdk.LoadTestnetConfig("http://catapult.internal.proximax.io:3000")
	if err != nil {
		panic(err)
	}

	// Use the default http client
	client := sdk.NewClient(nil, conf)

	height := big.NewInt(1)

	getBlockByHeight, resp, err := client.Blockchain.GetBlockByHeight(context.Background(), height)
	if err != nil {
		fmt.Printf("Blockchain.GetBlockByHeight returned error: %s", err)
		return
	}
	fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
	getBlockByHeightJson, _ := json.MarshalIndent(getBlockByHeight, "", " ")
	fmt.Printf("%s\n\n", string(getBlockByHeightJson))
}
```
### Get transactions from a block.
  * Param 1 - Block height
```go
height := big.NewInt(1)

getBlockTransactions, resp, err := client.Blockchain.GetBlockTransactions(context.Background(), height)
if err != nil {
	fmt.Printf("Blockchain.GetBlockTransactions returned error: %s", err)
	return
}
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
fmt.Printf("%s\n\n", getBlockTransactions)
```
### Get the current height of the chain.
```go
```
### Get the current score of the chain.
```go
```
### Get an array of BlockInfo for a given block height and limit.
```go
```
