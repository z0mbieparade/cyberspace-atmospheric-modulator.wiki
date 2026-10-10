# Undither Images 

Basically what it says on the tin. Images on cyberspace are run through a dithering pipeline to give them a neat monochrome retro look. This makes a lot of them absolutely impossible to understand. (If you want to read more about how this feature works you can [check this page out](Undither-Functionality).)

Enabling this setting allows you to hover over or long press an image or gif and see the original version of it.

![Undither Images setting](assets/settings-undither-images.png) 
You can fiddle with the **Press-and-hold-time** in settings to get it to work better if you're on a touch screen device.

<videocontrolswidth="800">
<sourcesrc="assets/elmo-undither.mp4"type="video/mp4">
</video>

**Warning:** some userscript managers, such as MonkeyScript, run scripts in a sandbox apart from the page. (I GUESS technically this is more safe, but irritating if you want to inject a page script.) After a hover finds nothing, **Settings > AtmoMod** says so under **Undither images**. It works in Tampermonkey and Greasemonkey. Monkeyscript however doesn't allow script injection.

Next: [Nick Colors](Nick-Colors)

