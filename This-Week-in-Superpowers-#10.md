Covering the weeks of 2016-04-10 to 2016-04-??.

![](http://i.imgur.com/4tUW139.png)

**This Week in Superpowers** is a weekly report about what's happening in the community!  
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

 * The Superpowers documentation is [being translated into Russian](http://sup.pajamdev.ru/) by passazhir
 * perplamps is [working on a top-down game for LOWREZJAM](https://twitter.com/perplamps/status/719727634905751552)

To be featured, make sure to tweet with the [#SuperpowersHTML5 hashtag](https://twitter.com/hashtag/SuperpowersHTML5)!

## Development news

 * Merged [CannonBody component editor improvements by Harraps](https://github.com/superpowers/superpowers-game/pull/49)
   * Bodies can now be oriented in addition to being offset
   * Basic support for groups and masks
   * Allow setting number of segments on cylinders
 * Merged [support for opacity in the font editor by w84miracle](https://github.com/superpowers/superpowers-game/pull/94)
 * Server tabs and project windows in the redesigned app [no longer have full access to Electron APIs](https://github.com/superpowers/superpowers-app/issues/27). Instead, a limited number of explicitly-exposed functions are made available through the new global `SupApp`.
 * Opening an asset in a new window now opens a full-blown project window with tabs and a collapsed sidebar.