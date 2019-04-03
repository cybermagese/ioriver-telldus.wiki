Battery status is implemented according to https://developer.telldus.com/blog/2015/02/19/introducing-battery-status

value of battery:

* 0-100 - percentage left, if the sensor reports this
* 253 - battery ok
* 254 - battery status unknown (not reported by this sensor type, or not decoded)
* 255 - battery low

At the moment their own sensors mostly report 254, but according to support it is fully implemented in the controller
