Hi.  So CharBook is planned to be a personal character sheet box for table top gaming.  Current feature list of the box itself:
* Space for full 8.5x11 sheets of paper
* Space for quite a few dice, pencils, figurines, etc.  This space is cut in to foam, and thus is customizable by simply removing the foam and putting different foam in it.
* A small tracking computer to help with a few mundane tasks, and with lots of open potential.

It is currently in a prototyping phase.  The cad model is in the repository along with the current prototype tracking computer source.  The modeling is being done in FreeCAD 1.0.0.  

This is an image of it when closed:
![](https://media.githubusercontent.com/media/shadowbane1000/CharBook/refs/heads/main/documentation/wiki_images/Screenshot%202025-03-03%20201346.png)
And here is an image of it when opened (without the foam and computer).  In the opened position, the right side consists of a large foam area, and the tracking computer on the bottom.  The left side has a small integrated dice tower that can be removed (not yet designed) to allow for additional foam, and another large area for foam.  While the center has a shallow section afor paper.
![](https://media.githubusercontent.com/media/shadowbane1000/CharBook/refs/heads/main/documentation/wiki_images/Screenshot%202025-03-03%20201443.png)
Initial versions will be 3d printed. future versions I may mill out of aluminum.  Whatever I do, I will probably thicken the front and put a 3d relief drawing on there.

Ideas (unsorted as of yet)  Most of these are much higher versions than the first version. I'm basically just vomiting all the ideas out here for later sorting, etc. Only the first 4 or so items are for the first version:
* Comp: first version of the computer is only able to perform OTA updates and connect to a wifi network.
* paper area might need a finger cutout to make it easer to get the papers out.
* paper area might need tiedown straps to hold the paper in the recess.
* dice tower folds up out of the case in to a vertical position
* Comp: ability to roll on custom charts, like my group's fumble chart.
* Comp: ability to configure via web server
* Comp: store stats and adjustable values for characters (HP, etc).
* Comp: broadcast select stats via bluetooth to allow other characters and DM to see them
* Comp: select from a collection of characters
* Comp: gets publicised information about nearby characters and stores them for later review
* Comp: user chooses if value is broadcast, and if DM or players can modify it.
* Comp: user can locally modify saved remote character data, but cannot broadcast it, and can always see both original and modified values (enables someone taking over someone elses character if they are absent)
* Comp: user can turn on/off wifi, bluetooth, from the main screen.
* Comp: user can adjust contrast from the main screen
* Comp: user can manage character list from the main screen.
* Comp: user can create/delete/etc screen configuration from the web server
* Comp: user can roll digital dice
* Comp: user can list equipment and similar things.  Each thing might have a page associated with it (think spell descriptions).
* Comp: text fields are rich text
* Comp: If the battery is large, user can charge a phone from the battery.
* Comp: RFID tags pull up characters by just scanning the tag (on the bottom of the character)
* Comp: Other tags can do other things?
* Comp: goes to sleep when it's not deal with user interaction.
* Comp: opens back up to where it left off once user touches touch screen.

The tracking computer will initially be one of these devices:
![Lilygo t5 4.7" epaper](https://lilygo.cc/cdn/shop/files/LILYGO-T5-E-PAPER_1.jpg?v=1715581318&width=1946)
All features of the device are listed on the [product home page](https://lilygo.cc/products/t5-4-7-inch-e-paper-v2-3), but in essence it has a ESP32S3 with 16MB flash and 8MB PSRAM, an SD card slot, and a battery charger/supply system, oh, and a fairly high resolution 4.7" epaper display with a touch screen.
Holes are provided to access the USB port, the SD Card port, and the 3 physical buttons via paperclip.  The buttons could probably be left off, but it might be a pain to reflash a bricked device by having to open the case.
To this I will initially be adding a very overkill [10000mAh LiPo battery](https://www.aliexpress.us/item/3256802089854622.html) as there is space, and nothing that needs to go in the space.  This can be scaled back based on preferences or cost simply by putting in a different single cell lipo battery. Additionally I will be playing around with the idea of having an RFID reader under the computer to allow it to read [these](https://www.aliexpress.us/item/3256806177426041.html?spm=a2g0o.order_list.order_list_main.10.4b971802FyxDaa&gatewayAdapt=glo2usa)small rfid tags that appear to be the perfect size for the base of D&D scale miniatures. This device should be sufficent for most of the ideas above. and battery usage will be minimal due to the epaper display and sleeping the processor.