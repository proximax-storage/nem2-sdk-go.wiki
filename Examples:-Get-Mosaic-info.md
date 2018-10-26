### Get mosaic information.
  * Param mosaic - Mosaic identifier.
  * Example Mosaic identifier: "nem:xem"
```go
package main

import (
	"encoding/json"
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
	"golang.org/x/net/context"
)

// Catapult-api-rest server.
const	( 
         baseUrl = "http://localhost:3000"
         networkType = sdk.MijinTest
)

// Simple Mosaic API request
func main() {

	conf, err := sdk.NewConfig(baseUrl,networkType)
	if err != nil {
		panic(err)
	}

	// Use the default http client
	client := sdk.NewClient(nil, conf)

        // Create a Mosaic identifier.
	// Example Mosaic identifier: "nem:xem"
        mosaicId, _ := sdk.NewMosaicIdFromName("nem:xem")

	// Get mosaic information.
	getMosaic, resp, err := client.Mosaic.GetMosaic(context.Background(), mosaicId)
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
// Create the Mosaics identifier.
xpxMosaicId, _ := sdk.NewMosaicIdFromName("proximax:xpx")
xemMosaicId, _ := sdk.NewMosaicIdFromName("nem:xem")

var mosaics sdk.MosaicIds
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, xpxMosaicId)
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, xemMosaicId)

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
// Create the Mosaics identifier.
xpxMosaicId, _ := sdk.NewMosaicIdFromName("proximax:xpx")
xemMosaicId, _ := sdk.NewMosaicIdFromName("nem:xem")

var mosaics sdk.MosaicIds
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, xpxMosaicId)
// Append attachment into Mosaics
mosaics.MosaicIds = append(mosaics.MosaicIds, xemMosaicId)
	
getMosaicNames, resp, err := client.Mosaic.GetMosaicNames(context.Background(), mosaics)
if err != nil {
	fmt.Printf("Mosaic.GetMosaicNames returned error: %s", err)
	return
}
getMosaicNamesJson, _ := json.MarshalIndent(getMosaicNames, "", " ")
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
fmt.Printf("%s\n\n", string(getMosaicNamesJson))
```
### Get an array of MosaicInfo from mosaics created under provided namespace.
  * First parameter - A Namespace identifier.
  * Second parameter - A Identifier of the mosaic after which we want the transactions to be returned.
if left empty, all the masaic related to the Namespace identifier will be returned.
  * Param 0 - The number of mosaics to return.
```go
namespaceId, _ := sdk.NewNamespaceIdFromName("nem")

getMosaicsFromNamespace, resp, err := client.Mosaic.GetMosaicsFromNamespace(context.Background(), namespaceId, nil, 0)
if err != nil {
	fmt.Printf("Mosaic.GetMosaicsFromNamespace returned error: %s", err)
	return
}

fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
for _, m := range getMosaicsFromNamespace {
	getMosaicsFromNamespaceJson, _ := json.MarshalIndent(m, "", " ")
	fmt.Printf("%s\n\n", string(getMosaicsFromNamespaceJson))
}
```