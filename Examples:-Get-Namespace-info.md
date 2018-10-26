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

	conf, err := sdk.NewConfig("http://localhost:3000",sdk.MijinTest)
	if err != nil {
		panic(err)
	}

	// Use the default http client
	client := sdk.NewClient(nil, conf)

	// Generate Id from namespaceName
	namespaceId, _ := sdk.NewNamespaceIdFromName("nem")

	getMosaicsFromNamespace, resp, err := client.Mosaic.GetMosaicsFromNamespace(context.Background(), namespaceId, nil, 0)
	if err != nil {
		fmt.Printf("Namespace.GetNamespace returned error: %s", err)
		return
	}
	fmt.Printf("Response Status Code == %d\n", resp.StatusCode)

	getNamespaceJson, _ := json.MarshalIndent(getMosaicsFromNamespace, "", " ")

	fmt.Printf("%s\n\n", string(getNamespaceJson))
}
```
### Get namespaces an account owns.
  * Param add - A Address struct.
  * Param dsid - Identifier of the namespace after which we want the transactions to be returned.
  * Param 0 - The number of namespaces to return.
```go
add := &sdk.Address{Address: "SAUUKSFBYHI57KTEXQNJWHOKXITF7T4BXON3GVTJ"}

getNamespacesFromAccount, resp, err := client.Namespace.GetNamespacesFromAccount(context.Background(), add, "", 0)
if err != nil {
	fmt.Printf("Namespace.GetNamespacesFromAccount returned error: %s", err)
	return
}
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
getNamespacesFromAccountJson, _ := json.MarshalIndent(getNamespacesFromAccount, "", " ")
fmt.Printf("%s\n\n", string(getNamespacesFromAccountJson))
```
### Get readable names for a set of namespaces.
```go
namespaceId, _ := sdk.NewNamespaceIdFromName("nem")
NamespaceIDs := sdk.NamespaceIds{
	List: []*sdk.NamespaceId{
		namespaceId,
	},
}

getNamespaceNames, resp, err := client.Namespace.GetNamespaceNames(context.Background(), NamespaceIDs)
if err != nil {
	fmt.Printf("Namespace.GetNamespaceNames returned error: %s", err)
	return
}
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
getNamespaceNamesJson, _ := json.MarshalIndent(getNamespaceNames, "", " ")
fmt.Printf("%s\n\n", string(getNamespaceNamesJson))
```
### Get an array of NamespaceInfo for a given set of addresses.
  * Param adds - A Addresses type.
  * Param dsid - Identifier of the namespace after which we want the transactions to be returned.
  * Param 0 - The number of namespaces to return.
```go
var Addresses []*sdk.Address

aliceAddress := &sdk.Address{Type: sdk.MijinTest, Address: "SCFWMP2M2HP43KJYGOBDVQ3SKX3Q6HFH6HZZ6DNR"}

carolAddress := &sdk.Address{Type: sdk.MijinTest, Address: "SAUUKSFBYHI57KTEXQNJWHOKXITF7T4BXON3GVTJ"}

Addresses = append(Addresses, aliceAddress)

Addresses = append(Addresses, carolAddress)

adds := &sdk.Addresses{
	List: Addresses,
}

getNamespacesFromAccounts, resp, err := client.Namespace.GetNamespacesFromAccounts(context.Background(), adds, "", 0)
if err != nil {
	fmt.Printf("Namespace.getNamespacesFromAccounts returned error: %s", err)
	return
}
fmt.Printf("Response Status Code == %d\n", resp.StatusCode)
getNamespacesFromAccountsJson, _ := json.MarshalIndent(getNamespacesFromAccounts, "", " ")
fmt.Printf("%s\n\n", string(getNamespacesFromAccountsJson))
```