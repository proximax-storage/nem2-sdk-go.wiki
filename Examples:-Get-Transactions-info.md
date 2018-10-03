### Get transaction information of transactionId or transactionHash.
Get transaction information for a given set of transactionId or transactionHash.
```go
package main

import (
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
	"golang.org/x/net/context"
)

// Simple Account API request
func main() {

	conf, err := sdk.LoadTestnetConfig("http://catapult.internal.proximax.io:3000")
	if err != nil {
		panic(err)
	}

	// Use the default http client
	client := sdk.NewClient(nil, conf)

	// Get transaction information for a given set of transactionId or transactionHash.
	// Param Hash - transactionId or transactionHash.
	// Example transactionId: "5BB4D6E2415CD84B7971BBAA"
	// Example transactionHash: "C95B61BF128BF8D7ED12B997197F2CC220BF33A19BBCF10C67B22086BED85ED6"
	getTransaction, resp, err := client.Transaction.GetTransaction(context.Background(), "5BB4D6E2415CD84B7971BBAA")
	if err != nil {
		fmt.Printf("Account.GetTransaction returned error: %s", err)
		return
	}
	fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
	fmt.Printf("%s\n\n", getTransaction.String())
}
```