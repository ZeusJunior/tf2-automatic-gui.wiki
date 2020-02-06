# Using the GUI

* [Configuration](https://github.com/ZeusJunior/tf2-automatic-gui/wiki/Usage#configuration)
* [Adding items](https://github.com/ZeusJunior/tf2-automatic-gui/wiki/Usage#adding-items)
* [Adding non-autopriced items](https://github.com/ZeusJunior/tf2-automatic-gui/wiki/Usage#adding-non-autopriced-items)
* [Changing items](https://github.com/ZeusJunior/tf2-automatic-gui/wiki/Usage#changing-items)
* [Removing items](https://github.com/ZeusJunior/tf2-automatic-gui/wiki/Usage#removing-items)

## Configuration
You should already have installed your tf2-automatic bot and have run it atleast once, if you haven't, please find out how to do that first [here](https://github.com/Nicklason/tf2-automatic/wiki)  

Before starting up, you should move your pricelist file from the bots folder (located at `/files/{yourusername}/pricelist.json`), to the GUI's config folder. Simply copy and paste or move it there.  
When you are done, move your pricelist file from the config folder back to the bots folder.  

It is OPTIONAL to use a https://prices.tf/ API key by renaming `/config/template.config.json` to `/config/config.json` and adding the API key. If you want one, ask Nicklason in the [Discord server](https://discord.tf2automatic.com/) 

Doubleclicking the `start.bat` file will open up a terminal and when it is done doing its things, it will automatically open a web browser where you will see this page:  
![](https://i.gyazo.com/37fb83f69c58e4500e57603d05c5957e.png)  
I will use the `Mann Co. Supply Crate Key` for all examples below  

## Adding items
You can add items using their SKU, their full name, or their https://backpack.tf/ stats page. Seperate items by a new line like so:
![](https://i.gyazo.com/0afc635bdfd56b006872b99c2e24a1d2.png)  
After clicking `Add`, you will see this page:  
![](https://i.gyazo.com/3534c2225dd75988755c03cf1f61f2c4.png)  
It is also possible to add an item list using the https://backpack.tf/ select markdown: http://prntscr.com/qse3b1 http://prntscr.com/qse3h6 . You do not have to remove "with x and x parts" or "painted pink", the GUI does that for you.

## Adding non-autopriced items
(Available in 1.5.0. Currently being tested, current version is 1.4.0. Adding the wiki guide early)  
Adding items that are not currently autopriced by https://prices.tf/ is also possible. It works the exact same way as adding items normally, except you have to add prices. You can do this by clicking "Add single item" in the navbar  
![](https://i.gyazo.com/d7b3ca1a4398cb307dd396cc0dd65524.png)

## Changing items
After having added your items, you can also change their prices. Do this by clicking on the item row. This will show a popup where you are able to change any info / prices. I think this speaks for itself
![](https://i.gyazo.com/715e4fa888cb42248cb57ef6c2c2fb5b.png)

## Removing items
You can remove items from your pricelist in two ways.  
1. By clicking `Delete all items`, this will show an extra confirmation popup asking if you're sure.  
2. By selecting the item in the items list and clicking `Delete selected` like so:  
![](https://i.gyazo.com/87bbda68e49ad54f2cd1105bfb9f5415.png)  
Please be aware that the second option does **NOT** have an extra confirmation asking if you're sure.