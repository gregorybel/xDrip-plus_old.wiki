Notes on blucon branch:
* you need to select limitter as input and not blucon!
* limitter will not work anymore
* you may need to set your own bt pass (6 digits on blucon) into:  private final String DEFAULT_BT_PIN = "170985";
* Code will request fixed blocks

Next steps for POC:
* add states and check it
* decode blocks, see nfc code (com.eveningoutpost.dexdrip.NFCReaderX) into xdrip, xdrip is able to decode the Libre blocks, so no needs to rewrite the fonctions 
* request correct blocks depending on answers


Next steps for correct implementations:
* create a real "blucon" devices and use blucon parameters (UUID)
* create a popup to input BT pin
* decodes blocks for BG, trend, battery, etc.......

Have fun!

Gregory

