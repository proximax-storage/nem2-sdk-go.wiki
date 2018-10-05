### Mosaic supply change transaction
Mosaic supply change transaction is used to assign supply to a mosaic.
* Following parameters are required:
  * **Mosaic Id**
    * Combination of namepsace name and mosaic name. For example “proximax.io:xpx”.
  * **Direction**
    * Could be Increase (0) or Decrease (1).
  * **Delta**
    * The amount of supply to increase or decrease.
````go
mosaicId, _ := sdk.NewMosaicId(big.NewInt(12763554090880030536), "mymosaic")
direction := 1
delta := big.NewInt(100000000000)

mosaicDefinition, err := sdk.NewMosaicSupplyChangeTransaction(
	sdk.NewDeadline(time.Hour*1),
	mosaicId,
	sdk.MosaicSupplyType(direction),
	delta,
	sdk.MijinTest,
)

// Sign transaction
stx, err := acc.Sign(mosaicDefinition)
if err != nil {
	panic(fmt.Errorf("NewMosaicSupplyChangeTransaction signing returned error: %s", err))
}

// Announce transaction
restTx, resp, err := client.Transaction.Announce(context.Background(), stx)
if err != nil {
	panic(err)
}
fmt.Printf("%s\n", restTx)
fmt.Printf("Response Status Code == %d\n\n", resp.StatusCode)
fmt.Printf("Hash: \t\t%v\n", stx.Hash)
fmt.Printf("Signer: \t%X\n\n", acc.KeyPair.PublicKey.Raw)
````
