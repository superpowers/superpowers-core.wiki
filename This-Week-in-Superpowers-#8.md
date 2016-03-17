Covering the week of 2016-03-11 to 2016-03-17.

![](http://i.imgur.com/4tUW139.png)

**This Week in Superpowers** is a weekly report about what's happening in the community!  
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

[![](http://i.imgur.com/cWPCchh.png)](https://twitter.com/LBrocklehurst/status/709083380692946944)

 * Liam Brocklehurst is [working on a beat-them-up](https://twitter.com/LBrocklehurst/status/709083380692946944)
 * Miguelito added [shadows](https://twitter.com/wtfmig/status/709663594942566400), [different weapons](https://twitter.com/wtfmig/status/709667544227950596) and [a shield](https://twitter.com/wtfmig/status/709672407896752128) to his chicken combat project
 * Michael Savchuk is [redesigning the ship](https://twitter.com/thePixelrobin/status/709561280848236544) for his boat game
 * Nattack is [working on a top-down medieval shooting game](https://twitter.com/NattackProg/status/710505016919007232)
 * Michael Seyne is [finishing up a 3D top-down space shooter tutorial game](https://twitter.com/MichaelSeyne/status/710036242436587520)
 * We livestreamed ourselves creating a Pac-man-like! Check out [the game](https://sparklinlabs.itch.io/pac-man-like), its [source project](https://github.com/superpowers-extra/pac-man-like-game) and [the VOD in English!](https://twitter.com/SuperpowersDev/status/709080371586048001)

To be featured, make sure to tweet with the [#SuperpowersHTML5 hashtag](https://twitter.com/hashtag/SuperpowersHTML5)!

[![](https://github.com/superpowers-extra/pac-man-like-game/raw/master/preview.png)](https://github.com/superpowers-extra/pac-man-like-game)

## New asset pack!

Part 2 of the Ninja Adventure asset pack is out! New snowy tilesets, portraits, monsters, background elements and soundtracks...

[![](http://i.imgur.com/fFlJ2f5.png)](https://github.com/sparklinlabs/superpowers-asset-packs/tree/master/ninja-adventure)

## Redesigned asset creation dialog

The asset creation dialog now has a title and icons for each asset type. Other dialogs will be updated similarly.

![](http://i.imgur.com/svQ39K1.png)

## Other development news

 * `SupClient.html()` was added to make dialog and component editor UI code shorter and sweeter. See [SupClient/typings/SupClient.html.d.ts](https://github.com/superpowers/superpowers-core/blob/6d92792a07f3b5371d49163f9fa2bb559f35e9a1/SupClient/typings/SupClient.html.d.ts) and [SupClient/src/html.ts](https://github.com/superpowers/superpowers-core/blob/6d92792a07f3b5371d49163f9fa2bb559f35e9a1/SupClient/src/html.ts)
 * We got started [on locking to avoid race conditions for long-running async operations](https://github.com/superpowers/superpowers-core/commit/8c03c9113f1b849f6693552192f78939c8467a9a) (see [#64](https://github.com/superpowers/superpowers-core/issues/67))
 * [Editor toolbars have been redesigned](https://github.com/superpowers/superpowers-core/commit/cf9552d262f1a226495ca4b1af7b893cab484d9d) (screenshot soon!)
 * Work is continuing on the app. Here's [a quick and dirty mockup of the home screen](http://i.imgur.com/zoPZqtX.png) which shows how it could be organized.

![](http://i.imgur.com/zoPZqtX.png)