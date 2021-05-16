Hscript is just haxe so a lot of it will require documentation. 
Link to [Flixel](https://api.haxeflixel.com/flixel/index.html)
Link to [Haxe](https://api.haxe.org)

I'll list types I've given you first. (These apply to all hscript things!)

FlxSprite: Basic Sprite. Basically what you use to make anything visual.
FlxSound: Sound, what you use to play any audio.
FlxAtlasFrames: Basically how you make animated stuff
FlxGroup : A group of some kind. Runs Update on everything in it.
FlxAngle: Helper with angles
FlxMath: Helper with math
FlxG: Global shit; Please don't edit the save data! 🥴 
FlxTimer: Helper to time shit
FlxTween: Tween things
Std: Convert types with da standard library
StringTools: Sadly you can't use it like regular haxe but can still use it like a static class.
Conductor: What the game uses to keep time. You can check out its source but I ain't making any documentation :hueh:
makeRangeArray: A function, lets you make... range arrays. Max is FIRST! Fucked me up a ton of times.
FNFAssets: Lets you read files. Don't worry gamers, you can't write files.
MetroSprite: Like FlxSprite but plays animation on beat. 3rd parameter is if they "dance in place", meaning they only have 1 dance anim, or they don't, where they have 2 dance anim.

That's all the shared stuff, but now characters & stages/modcharts are seperate.

(TODO, FINISH THE REST OF THIS SHIT)