Covering the week of 2016-01-22 to 2016-01-28.

![](http://i.imgur.com/4tUW139.png)

**This Week in Superpowers** is a weekly report about what's happening in the community!  
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

 * Panda Owl released [Blackjack](https://twitter.com/thepandaowl/status/691025656574902272) ([Play](http://gamejolt.com/games/blackjack/121212))
 * Anatagawa built a [Flappy Bird clone](http://game.anatagawa.fr/superpowers/Flappy/)
 * Michael Savchuk is [working on a 3D boat game](https://twitter.com/ThePixelRobin/status/689500247194660865) with [a 3D tileset](https://twitter.com/ThePixelRobin/status/691726594440720384)
 * Luke Lan Faust is working on [a 3D rhythm game](https://twitter.com/LukeLanFaust/status/691719980220481536)
 * Sparklin Labs [will be at La Cantine in Brest on February 18th](http://www.lacantine-brest.net/event/table-ronde-demo-autour-de-superpowers/) for talks and demos
 * Arubinu made [a full-blown Sokoban game](http://arubinu.free.fr/sokoban/) ([source code](https://github.com/Arubinu/Superpowers-Sokoban))
 * Antarka have released more [video tutorials in French](https://www.youtube.com/playlist?list=PL6ycD1HHwqF8u1SCN1D-hqJS9CmrXm7AA)
 * The Superpowers LÖVE shooter demo [has been added to GitHub](https://github.com/superpowers-extra/love2d-shooter-game)

## Drag'n'drop assets right into a scene!

![](http://i.imgur.com/Bw7g62m.gif)

## Redesigned launcher work

The redesigned stand-alone launcher has gained [internationalization support](https://github.com/superpowers/superpowers-launcher/commit/fa771bee6463ce93544bfc9403fc599134ec1740) and [a resizable sidebar](https://github.com/superpowers/superpowers-launcher/commit/de179d10ba47cd9adbf1f32f77b14c9f65488c6f).

Support for [managing your favorite servers](https://github.com/superpowers/superpowers-launcher/commit/b33f45242b67a3a2662506383d0f6138a4b8a149) is just landed too. It should be used together [with a server running the `new-launcher` branch](https://github.com/superpowers/superpowers/tree/new-launcher).

## Pull requests and other development news

 * [Extend min/max zoom levels in various editors](https://github.com/superpowers/superpowers-game/pull/47) by @anatagawa
 * [Russian translation of Superpowers Game](https://github.com/superpowers/superpowers-game/pull/45) by @passazhir
 * Superpowers's dialogs have been extracted [into their own package](http://npmjs.com/package/simple-dialogs) ([repository](https://github.com/sparklinlabs/simple-dialogs))
 * `SupClient.ProjectClient.editAsset` and `.editResource` [now automatically report errors](https://github.com/superpowers/superpowers/commit/c0e825aeb2b819dcb55be67cf8e8bc16c90983d1)
 * Resize handles won't pop-in anymore after the page has loaded ([resize-handle commit](https://github.com/sparklinlabs/resize-handle/commit/1f3ba0358df0dfd3ea3302daa20a1a0369c2f0b6))
 * Work to localize server-side errors [has started](https://github.com/superpowers/superpowers/issues/79)
 * Our build scripts were [ported to ES6](https://github.com/superpowers/superpowers/commit/74ea6dedecce14b13b3ebe40eec6da5d3a7cb65a) and [build-time i18n was simplified](https://github.com/superpowers/superpowers/commit/e132f4ed2342bfae7b4fbb9c8c4767c9d5c760b6)
 * `npm run build` was made much less verbose and build path filtering can now include slashes
 * And lots more smaller stuff...

## Help wanted! ^_^

We've submitted [a pull request](https://github.com/up-for-grabs/up-for-grabs.net/pull/349) to include Superpowers and Superpowers Game in http://up-for-grabs.net.

There are lots of issues in the various repositories for planned features or bugs to fix. We'd love your help so if something tickles your fancy, comment and ask for guidance if needed. We'll be happy to get you up to speed!

 * https://github.com/superpowers/superpowers/issues
 * https://github.com/superpowers/superpowers-game/issues
 * https://github.com/superpowers/superpowers-common-plugins/issues