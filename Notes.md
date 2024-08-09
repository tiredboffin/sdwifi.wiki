# Collisions

- SD bus is not designed for multiple Hosts. 
- The Host and ESP32 have to somehow cooperate out-of-band to avoid the collisions or implement some logic to try to minimize the probability of the collisions and to recover from the collisions.
- Host logic is often given and cannot be modified in many interesting use cases.
- On practice, if the time ESP32 blocks the SD is below some threshold T1 then the Host might not notice any issues
- Otherwise 
  - Case 1: Card reader reports "detected capacity change to 0" (i.e. "card removed") to the Host. Example : SD Wifi dev board.
  - Case 2: Same as Case 1 plus the card reader immediately performs a power cycle. Example: No name multi-slot reader
  - Case 3: Card reader reports I/O error and performs a power cycle but if and only if there is an ongoing read/write operation. Example: Fujifilm X-E2 embedded card reader, TS-RDF5 Transcend reader etc.

So to make SD WiFi Pro work reliably in the above scenarios

- req 1: ESP32 code must detect the Host activity by monitoring PIN 33.
- req 2: It must guarantee the maximum time it has the control over SD is below the threshold T1.

Req 1 implementations depends on the communication mode (SPI or SD) that is used by the Host. Ideally, ESP32 should adapt to the mode automatically or implement a configuration parameter if this cannot be implemented reliably. The issue with SD WifI Pro implementation is that CMD cannot be monitored. It seems that the Host activity detection can only work reliably when the Host uses SPI mode. In SD mode if the Host 

Req 2 ... to be continued










   

