Covering the week of 2016-01-29 to 2016-02-04.

![](http://i.imgur.com/4tUW139.png)

**This Week in Superpowers** is a weekly report about what's happening in the community!  
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

 * The Global Game Jam happened.
  * Sparklin Labs and friends released [Lumberjack Jacques and the Ritual of Doom](http://sparklinlabs.itch.io/lumberjack)
  * (others?)
 * TheSoozesayer is working on [a 2D top-down game with procedurally generated dungeons](https://twitter.com/TheSoozesayer/status/692879933899612160/photo/1)
 * Crazyrems released [Taxdri, a 3D taxi driving game](https://crazyrems.itch.io/taxdri)
 * ZeAmateis has been [playing around with the tile map editor](https://twitter.com/ZeAmateis/status/694246274174996481) and Sphax's BDCraft textures
 * Brawrdon is working on [Blip Blop, a mobile arcade game](https://twitter.com/Brawrdon/status/693154512970866688)
 * Phrawger and his team released [Catastrophic Breakdown](http://phrawger.itch.io/catastrophic-breakdown)
 * TheTitim released [a top-down shooting game](http://blackpool.itch.io/shooter)
 * Game from Scratch started [a Superpowers tutorial series](http://www.gamefromscratch.com/post/2016/02/01/Superpowers-Tutorial-Series-Part-One-Getting-Started.aspx)

[![](http://i.imgur.com/tj6v33c.png)](http://sparklinlabs.itch.io/lumberjack)
## Global Game Jam improvements

We spent the week end doing the Global Game Jam, giving us a great opportunity to find and fix many bugs. As a result, the following was fixed or improved:

 * [Dropping assets in component editors](https://github.com/superpowers/superpowers-game/commit/09148003d6fdbf2f118cedc27916e76acb27bb52)
 * [The font editor's Download button](https://github.com/superpowers/superpowers-game/commit/463fea4d91a2bc46a08189b1e0d3e5e2286001f9)
 * [URLs now turn into links in the chat](https://github.com/superpowers/superpowers-common-plugins/commit/2ecbd629f7fd454e4d8e09bb64351233dfd00c24)
 * [The Z position of an actor is no longer overwritten by ArcadePhysics 2D](https://github.com/superpowers/superpowers-game/commit/23fbd798e58f12ed0d547f1e0c09b384f46d7c66)
 * [Some TypeScript errors were not reported correctly](https://github.com/superpowers/superpowers-game/commit/f16125267ae85a23b91f89a2f68bda3b9ca86428)
 * [A bug with shaders in SpriteRenderer.setColor was fixed](https://github.com/superpowers/superpowers-game/commit/b2d632e6e77fdd9ba6d07029900967d4e1a6535d)
 * When picking actors with the mouse in the scene editor, clicking again will now [cycle through all hovered actors!](https://github.com/superpowers/superpowers-game/commit/01901bbcf5fef9f333bfaf7ee6a0c58b33ce2287)

## Next release?

We've been delaying the next release a bit because we're getting close to a first version of the redesigned launcher.

Instead of having a Superpowers v0.20 release that includes the launcher, the server and Superpowers Game, we'll be splitting them into:

 * Superpowers Launcher v1.0: a platform-specific package including Electron
 * Superpowers Server v1.0: a small platform-independent package
 * Superpowers Game v1.0: also a small platform-independent package

Going forward, you'll only have to redownload the launcher from the website from time to time. The server and Superpowers Game (as well as other systems you might want to install) will be downloaded and checked for updates automatically.

By splitting them up, we'll have smaller downloads and faster release cycles. But before that, we need to finish up all that work.

## Pull requests and other development news

 * AgileJoshua submitted initial Swedish translations [for Superpowers](https://github.com/superpowers/superpowers/pull/100) and [Superpowers Game](https://github.com/superpowers/superpowers-game/pull/63)
 * FlorentPoujol fixed [the `data-path` server option being ignored](https://github.com/superpowers/superpowers/pull/91)
 * nounoursheureux [made sure newly-created folders aren't collapsed](https://github.com/superpowers/superpowers/pull/94)
 * chrisbubernak [added a button for filtering the asset tree](https://github.com/superpowers/superpowers/pull/93) (being reviewed!)
 * AgileJoshua [has fixed multi-touch on iOS](https://github.com/superpowers/superpowers-game/pull/65) (being reviewed!)
 * felladrin [translated Superpowers Game in Brazilian Portuguese](https://github.com/superpowers/superpowers-game/pull/52)

There are even more pull requests in the pipeline, we'll mention them next week when we've had the chance to review them.
We're thrilled by the amount of contributions!

In other news:

 * Superpowers's dialog system was extracted into [its own repository](https://github.com/sparklinlabs/simple-dialogs) and [npm package](http://npmjs.com/package/simple-dialogs) ([demo](http://sparklinlabs.github.io/simple-dialogs/))
 * In Superpowers Game, [a sprite's grid size will now automatically be setup on first upload](https://github.com/superpowers/superpowers-game/commit/6d9c661334dc841b41b6aa09b1116e1429a81054)

## Help wanted! ^_^

There are lots of issues in the various repositories for planned features or bugs to fix. We'd love your help so if something tickles your fancy, comment and ask for guidance if needed. We'll be happy to get you up to speed!

 * https://github.com/superpowers/superpowers/issues
 * https://github.com/superpowers/superpowers-game/issues
 * https://github.com/superpowers/superpowers-common-plugins/issues