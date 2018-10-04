### Transfer Transaction
```go
package main

import (
	"context"
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
	"time"
)

func main() {

	host := "http://catapult.internal.proximax.io:3000"

	conf, err := sdk.LoadTestnetConfig(host)
	if err != nil {
		panic(err)
	}

	p, err := sdk.NewAccount("0F3CC33190A49ABB32E7172E348EA927F975F8829107AAA3D6349BB10797D4F6", sdk.MijinTest)

	// Use the default http client
	client := sdk.NewClient(nil, conf)

	ttx, err := sdk.NewTransferTransaction(
		sdk.NewDeadline(time.Hour*1),
		sdk.NewAddress("SBILTA367K2LX2FEXG5TFWAS7GEFYAGY7QLFBYKC", sdk.MijinTest),
		sdk.Mosaics{sdk.Xem(10000000)},
		sdk.NewPlainMessage(""),
		sdk.MijinTest,
	)

	stx, err := p.Sign(ttx)
	if err != nil {
		panic(fmt.Errorf("TransaferTransaction signing returned error: %s", err))
	}

	// Get the chain height
	restTx, resp, err := client.Transaction.Announce(context.Background(), stx)
	if err != nil {
		panic(err)
	}
	fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
	fmt.Println("Transaction Hash:", stx.Hash)
	fmt.Printf("%s\n\n", restTx)
}
```