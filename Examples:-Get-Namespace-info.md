### Get namespace information.
  * Param - A Namespace identifier.
```go
package main

import (
	"encoding/json"
	"fmt"
	"github.com/proximax-storage/nem2-sdk-go/sdk"
	"golang.org/x/net/context"
)

// Simple Namespace API request
func main() {

	conf, err := sdk.LoadTestnetConfig("http://catapult.internal.proximax.io:3000")
	if err != nil {
		panic(err)
	}

	// Use the default http client
	client := sdk.NewClient(nil, conf)

	getNamespace, resp, err := client.Namespace.GetNamespace(context.Background(), "84B3552D375FFA4B")
	if err != nil {
		fmt.Printf("Namespace.GetNamespace returned error: %s", err)
		return
	}
	fmt.Printf("Response Status Code == %d\n", resp.StatusCode)

	getNamespaceJson, _ := json.MarshalIndent(getNamespace, "", " ")

	fmt.Printf("%s\n\n", string(getNamespaceJson))
}
```
### Get namespaces an account owns.
```go
```
### Get readable names for a set of namespaces.
```go
```
### Get an array of NamespaceInfo for a given set of addresses.
```go
```