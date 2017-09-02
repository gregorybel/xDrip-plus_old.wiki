Notes on blucon branch:
* you need to select limitter as input and not blucon!
* limitter will not work anymore
* you may need to set your own bt pass (6 digits on blucon) into:  private final String DEFAULT_BT_PIN = "170985";
* Code will request fixed blocks

Next steps for POC:
* add states and check it
* decode blocks: ok
* request correct blocks depending on answers: ok
* display value: ok
* why value * 1000?: because dex doesnt support double value so converting it into int
* stop xdrip trying to connect to blucon? => Disable timer, how?


Next steps for correct implementations:
* create a real "blucon" devices and use blucon parameters (UUID)
* create a popup to input BT pin
* decodes blocks for BG, trend, battery, etc.......

Have fun!

Gregory

