Covering the weeks of 2016-02-28 to 2016-03-10.

![](http://i.imgur.com/4tUW139.png)

**This Week in Superpowers** is a weekly report about what's happening in the community!  
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

It's been a couple of weeks since the last edition. Lots happened in the community!

 * Shadow Tzu wrote a tutorial for [publishing a mobile Superpowers game with the latest version of Intel XDK](http://www.tzu3d.com/tutorials/Superpowers/tuto-1-Intel%20XDK.html)
 * Miguelito started [playing around with Superpowers](https://twitter.com/wtfmig/status/707855432266739712), mainly [squishy squishy chickens](https://twitter.com/wtfmig/status/707887572807229441)
 * Antarka is [getting ready to release SupraBomba v1](https://twitter.com/Team_antarka/status/707657708330156032)
 * Luke Lan Faust's rhythm game is [looking better every week!](https://twitter.com/LukeLanFaust/status/705184044179333120)
 * We've [sent out a couple Leonard plushies](https://twitter.com/SparklinLabs/status/705123990034055170) to some of our [Patreon supporters](https://www.patreon.com/SparklinLabs)
 * The WestIndieCollective in Rennes, France has been [hosting a couple Superpowers workshops](https://twitter.com/WestIndieC/status/704587399934963712)
 * Michael Savchuk is still [working on cool stuff with boats](https://twitter.com/thePixelrobin/status/705982846649798656) and [sailing](https://twitter.com/thePixelrobin/status/705803951694680064) :D
 * Studio pamplemousse is [working on a multiplayer 2D space shooter](https://twitter.com/TheTitim/status/707626576297521153)
 * MadCat's [game project got a new environment](https://twitter.com/Stralke/status/703717450383298562)

## Development news

No major new features over the last couple of weeks, but quite a bit of groundwork, clean up and bugfixes.

 * A new `toolbar.css` stylesheet has been made available to all editors in SupClient, for styling toolbars like the one found in the model editor.
 * Automated Travis deployment for Superpowers Core was added (not yet tested)
 * Various minor improvements and fixes
 * Superpowers Game
  * ArcadePhysics 2D got a couple bugfixes for tilemaps
  * Lots of [clean up](https://github.com/superpowers/superpowers-game/commit/914f6c01e81b7c836132a92cc2f06163c334782f)
  * Component updaters [now expect asset subscribers in their constructor](https://github.com/superpowers/superpowers-game/commit/3e9e1f2d51edbe83e0c35cf833fb6a791cfd6895) rather than a bunch of callback
  * [Scenes can be dropped in prefab fields again](https://github.com/superpowers/superpowers-game/commit/d1ce643b7a22ea7d393bef1fe6032a1dcf2720d1)
  * Fixed [a few acquired resources not being released afterwards](https://github.com/superpowers/superpowers-game/commit/112b087bb99464fa9895f9a82e3d22aa3f7ab912)
  * Various other bugfixes