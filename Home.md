Hi.  So CharBook is planned to be a personal character sheet box for table top gaming.  Current feature list of the box itself:
* Space for full 8.5x11 sheets of paper
* Space for quite a few dice, pencils, figurines, etc.  This space is cut in to foam, and thus is customizable by simply removing the foam and putting different foam in it.
* A small tracking computer to help with a few mundane tasks, and with lots of open potential.

It is currently in a prototyping phase.  The cad model is in the repository along with the current prototype tracking computer source.  The modeling is being done in FreeCAD 1.0.0.  

This is an image of it when closed:
![](https://media.githubusercontent.com/media/shadowbane1000/CharBook/refs/heads/main/documentation/wiki_images/Screenshot%202025-03-03%20201346.png)
And here is an image of it when opened (without the foam and computer).  In the opened position, the right side consists of a large foam area, and the tracking computer on the bottom.  The left side has a small integrated dice tower than ca be removed (not yet designed), and another large area for foam.
![](https://media.githubusercontent.com/media/shadowbane1000/CharBook/refs/heads/main/documentation/wiki_images/Screenshot%202025-03-03%20201443.png)
The tracking computer will initially be one of these devices:
![Lilygo t5 4.7" epaper](https://lilygo.cc/products/t5-4-7-inch-e-paper-v2-3)
All features of the device are listed on the [product home page](https://lilygo.cc/products/t5-4-7-inch-e-paper-v2-3), but in essence it has a ESP32S3 with 16MB flash and 8MB PSRAM, an SD card slot, and a battery charger/supply system, oh, and a fairly high resolution 4.7" epaper display.
To this I will initially be adding a very overkill 10000mAh lipo battery as there is space, and nothing that needs to go in the space.  This can be scaled back based on preferences or cost simply by putting in a different single cell lipo battery. Additionally I will be playing around with the idea of having an RFID reader under the computer to allow it to read [these](https://www.aliexpress.us/item/3256806177426041.html?spm=a2g0o.order_list.order_list_main.10.4b971802FyxDaa&gatewayAdapt=glo2usa)small rfid tags that appear to be the perfect size for the base of D&D scale miniatures.