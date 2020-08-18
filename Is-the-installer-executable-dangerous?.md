We already [received reports](https://github.com/ewerybody/a2/issues/186) that our installer executable might be dangerous.

Currently due to the **lack of a** [**Code-Signing-Certificate**](https://en.wikipedia.org/wiki/Code_signing) Windows should pop up the **Microsoft Defender SmartScreen** thingy (see below). Although we tried to provide all the possible information on the executable. 

OK. Now what can be done? Well, short term?:

* Get the **source**
  * clone or fork a2 from github right away
  * see [setting-you-up](https://github.com/ewerybody/a2/wiki/setting-you-up) for more
  * run it directly
* **trust** us
  * make sure you download the installer ONLY from the github releases page:
  * admire the <kbd>Verified</kbd> barge on the release
  * [download an installer executable](https://github.com/ewerybody/a2/releases) and **run** it
  * in the SmartScreen popup
    * hit [More info](#more-info)
    * hit [Run Anyway](#run-anyway)

Long term?:
* Sure there seems to be no way pass spending the money,
* buy a certificate,
* put the signing process into the installer build script

But .. pardon me, for now I'll keep it like it is and when we move to the a2script organization we'll do it! 👍 :)


### more info
![more info](https://i.imgur.com/bcpMZCs.png)
### run anyway
![Run Anyway](https://i.imgur.com/Q1QMZFD.png)