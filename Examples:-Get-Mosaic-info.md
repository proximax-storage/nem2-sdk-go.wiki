### Get mosaic information.
  * Param mosaic - Mosaic identifier.
  * Example Mosaic identifier: "D525AD41D95FCF29"
```go
package main

import (
	"encoding/json"
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
	"golang.org/x/net/context"
)

// Simple Mosaic API request
func main() {

	conf, err := sdk.LoadTestnetConfig("http://catapult.internal.proximax.io:3000")
	if err != nil {
		panic(err)
	}

	// Use the default http client
	client := sdk.NewClient(nil, conf)

	// Get mosaic information.
	// Param mosaic - Mosaic identifier.
	// Example Mosaic identifier: "D525AD41D95FCF29"
	getMosaic, resp, err := client.Mosaic.GetMosaic(context.Background(), "D525AD41D95FCF29")
	if err != nil {
		fmt.Printf("Mosaic.GetMosaic returned error: %s", err)
		return
	}
	getMosaicJson, _ := json.MarshalIndent(getMosaic, "", " ")
	fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
	fmt.Printf("%s\n\n", string(getMosaicJson))
}
```
### Get information for a set of mosaics.
  * Param mosaics - A MosaicIds struct.
```go
var mosaics sdk.MosaicIds
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, "D525AD41D95FCF29")
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, "D525AD41D95FCF28")

getMosaics, resp, err := client.Mosaic.GetMosaics(context.Background(), mosaics)
if err != nil {
	fmt.Printf("Mosaic.GetMosaics returned error: %s", err)
	return
}
getMosaicsJson, _ := json.MarshalIndent(getMosaics, "", " ")
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
fmt.Printf("%s\n\n", string(getMosaicsJson))
```
### Get readable names for a set of mosaics.
 * Param mosaics - A MosaicIds struct.
```go
var mosaics sdk.MosaicIds
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, "D525AD41D95FCF29")

getMosaicNames, resp, err := client.Mosaic.GetMosaicNames(context.Background(), &mosaics)
if err != nil {
	fmt.Printf("Mosaic.GetMosaicNames returned error: %s", err)
	return
}
getMosaicNamesJson, _ := json.MarshalIndent(getMosaicNames, "", " ")
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
fmt.Printf("%s\n\n", string(getMosaicNamesJson))
```