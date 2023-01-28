A digital buffer circuit whose output can be “electronically” disconnected from its output circuitry when required. This type of Buffer is known as a 3-State Buffer or more commonly a Tri-state Buffer.

A Tri-state Buffer act like as an input controlled switch with an output that can be electronically turned “ON” or “OFF” by means of an external “Control” or “Enable” ( EN ) signal input. This control signal can be either a logic “0” or a logic “1”. The signal resulting in the Tri-state Buffer being in one state allowing its output to operate normally producing the required output or in another state were its output is blocked or disconnected.

A tri-state buffer requires has two inputs. One is the data input and the other is the enable or control input as shown.



![tri](https://user-images.githubusercontent.com/113415528/215247963-313f73d0-95de-4367-a98d-23ef1ddb152a.png)

            Fig. Tri-state Buffer  

Truth table:  

|Data|Control/Enable|Output|
|------|-----|-------|
|0|0|z|
|1|0|z|
|0|1|0|
|1|1|1|