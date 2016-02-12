Covering the week of 2016-02-05 to 2016-02-11.

![](http://i.imgur.com/4tUW139.png)

**This Week in Superpowers** is a weekly report about what's happening in the community!  
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

 * On Friday night, [Lumberjack Jacques and the Ritual of Doom](http://sparklinlabs.itch.io/lumberjack) was awarded one of the three jury's choice awards at the Global Game Jam Playtime in Strasbourg. @NoDevAtAll have [pictures of the event](https://twitter.com/nodevatall).
 * Shqiptar is working on [Delaunay triangulation for a navigation mesh system](https://twitter.com/Malaj_Alexandre/status/696037160487690240)
 * [More](https://twitter.com/ThePixelRobin/status/695812663444533248) [cool](https://twitter.com/ThePixelRobin/status/696926911793123328) [GIFs](https://twitter.com/ThePixelRobin/status/696073129060249600) on ThePixelRobin's 3D boat game
 * ShadowTzu made [Magic Bag](http://gamejolt.com/games/magic-bag/124002) for the GameJolt GDC Jam
 * GameFromScratch released [part 3 of their Superpowers tutorial series](https://twitter.com/gamefromscratch/status/697106999675351042)
 * Michael Seyne has started [a series of tutorials with free assets and source projects](http://itch.io/t/15844/superpowers-tutorial-1-pong)
 * LukeLanFaust's rhythm game [is progressing nicely!](https://twitter.com/LukeLanFaust/status/697171198736601092)
 * Next week, [Sparklin Labs](https://twitter.com/SparklinLabs) will be in Brest, France [for Superpowers workshops](http://www.plguerin.fr/wp-content/uploads/f%C3%A9vrierjeunesseinternet1.jpg) with [the Cosmic Cats](http://leschatscosmiques.net/stockage/mewsletters/2016-02-fevrier.html). Expect some livestreaming!

To be featured, make sure to tweet with the [#SuperpowersHTML5 hashtag](https://twitter.com/hashtag/SuperpowersHTML5)!

## Making our work on Superpowers sustainable

It's been a year and a half since we (Bilou, Pixel-boy and Elisée) started working on Superpowers. Thanks to generous support from the community [on Patreon](https://www.patreon.com/SparklinLabs) and during early access on Gumroad, we've been able to do it full-time so far. But with our current financial situation, we can't afford to keep going like that for much longer.

So we've been looking for work on the side, to be able to continue this awesome beast of a project... and: good news! Bilou and Elisée have found long-term gigs and Pixel-boy will be doing some contract work soon.

What does that mean? Well, we'll definitely have less time to spend on Superpowers every week. Buuuuut! now we don't have to worry so much about making rent every month, and it's remote work with a pretty flexible schedule so, short of being paid to work on Superpowers itself full-time, it's the best outcome we could hope for!

Thanks again to everyone supporting us. We'll do our very best to keep earning it by releasing cool open source stuff! :)

## Work on the desktop app

The launcher has been renamed "desktop app" since it's becoming more than a simple launcher.

There's now a splashscreen during which the app will check for updates automatically.

[![](http://i.imgur.com/fjVk2GV.gif)](https://twitter.com/SuperpowersDev/status/697251393757954048)

There were various other improvements, [check out the master branch](https://github.com/superpowers/superpowers-app/commits/master) for commits.

Up next is getting the app to automatically install Superpowers Core (server/client stuff) and systems, then adding the user interface for managing your local server! We're getting close to something that can be released...

## Upgrading to latest Node.js!

We're now [building](https://github.com/superpowers/superpowers/commit/fc8f6dea0c7592d35423cf503d437fa7f3a966e0) and [recommending](https://github.com/superpowers/docs.superpowers-html5.com/commit/63db98e97622f490737a7587f9cdef367d97e27c) that developers build Superpowers with the latest version of Node.js, the 5.x series.

As it turns out, Electron is already shipping with it so we were already (unknowingly) extensively testing it. So might as well run with it everywhere!

## Pull requests and other development news

We've had a very busy week with our new jobs as well as work on the desktop app so we didn't get the chance to review many pull requests. Next week we'll be away from home for the Superpowers workshops in Brest, so pull requests might linger for a little while longer. Sorry!

 * @FlorentPoujol [fixed](https://github.com/superpowers/superpowers-game/pull/68) a recent Superpowers Game text input fix that introduced a bug

## Help wanted! ^_^

There are lots of issues in the various repositories for planned features or bugs to fix. We'd love your help so if something tickles your fancy, comment and ask for guidance if needed. We'll be happy to get you up to speed!

 * https://github.com/superpowers/superpowers/issues
 * https://github.com/superpowers/superpowers-game/issues
 * https://github.com/superpowers/superpowers-common-plugins/issues