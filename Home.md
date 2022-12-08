Welcome to Joric's Pinecil wiki!

## How to use Pinecil V2 Bluetooth Client

* Download [Pinecilv2_EN.bin](https://github.com/joric/IronOS/releases/latest/download/Pinecilv2_EN.bin)
* Download Blisp flasher: [Windows](https://github.com/joric/blisp/releases/latest/download/blisp-win64.zip), [Linux](https://github.com/joric/blisp/releases/download/win64/blisp-linux.tgz)
* Hold "-" button, connect to USB; flash firmware with `blisp write -c bl70x --reset Pinecilv2_EN.bin`
* Open https://joric.github.io/pinecil press connect button, choose "Pinecil".

## Troubleshooting

* If it doesn't show up in the browser explorer - check device name, unpair/disconnect it from elsewhere.
* To roll back changes, flash stock firmware: [pinecilv2-release-2.18.zip](https://github.com/joric/IronOS/releases/download/v2.18/pinecilv2-release-2.18.zip) or [dev-2.20](https://github.com/joric/IronOS/releases/tag/dev-1444f9) (long "-" to see version).
* You can download latest BLE firmware at https://github.com/Ralim/IronOS/releases/

Video:

[![](http://img.youtube.com/vi/damRcWwXpbA/hqdefault.jpg)](https://youtu.be/damRcWwXpbA)

## References

* https://wiki.pine64.org/wiki/Pinecil Pine64 official wiki (check out Development Projects section)
* https://github.com/NordicSemiconductor/bluetooth-numbers-database Nordic BLE database, may be useful
* https://ralim.github.io/IronOS/ official IronOS repository (usually in sync so you can try releases from there)
* https://pine64.com/product/pinecil-smart-mini-portable-soldering-iron/ Buy Pinecil V2 here
* https://github.com/Ralim/IronOS/discussions/1257 all Aliexpress's pinecils are conterfeit/not V2
* https://pinecil.pine64.org/ Pinecil V2 authenticity checker
* https://www.jbctools.com/jbcsoftware.html BLE-enabled JBC b-Iron (direct links to APK/iOS software)
