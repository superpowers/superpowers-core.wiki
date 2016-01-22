Covering the week of 2016-01-15 to 2016-01-21.

![](http://i.imgur.com/4tUW139.png)

**Welcome to our first edition of This Week in Superpowers**, a weekly report about what's happening in the community! 
Superpowers is [an open source HTML5 2D+3D game maker](http://superpowers-html5.com/) featuring real-time collaboration and incredible extensibility.

## Community news

 * Metylene released [Ninja Conquete](http://game.metylene.xyz/ninja/)
 * Harraps released [SuperPower Chess](http://harraps.itch.io/superpower-chess)
 * Crazyrems is [working on a Taxi Cab game](https://twitter.com/Crazyrems/status/689252161662922754) for [1GAM](http://www.onegameamonth.com/) (and recently released [Quest Giver](http://crazyrems.itch.io/quest-giver))
 * Bokopi has [started a Monopoly game project](https://twitter.com/bokopii/status/689490165593718785) and is looking for help
 * Antca has created a repository for his [npm plugin for Superpowers Game](https://github.com/antca/superpowers-package-manager-plugin)
 * Antarka has started [a series of video tutorials in French](https://www.youtube.com/playlist?list=PL6ycD1HHwqF8u1SCN1D-hqJS9CmrXm7AA)
 * Sparklin Labs has resumed work on our 2D platformer game for PC and mobile. It will star [this little guy](https://twitter.com/2Pblog1/status/648901927070208000). More soon!

## Work on the redesigned Superpowers launcher has resumed

No Superpowers release this week as we're working on the redesigned launcher for v1.0 and no urgent bugs have popped up in v0.19.0. Work is happening in the [`superpowers-launcher` repository](https://github.com/superpowers/superpowers-launcher).

Great news: We got entirely automated builds with Travis ([.travis.yml](https://github.com/superpowers/superpowers-launcher/blob/v0.0.6/.travis.yml), [build log](https://travis-ci.org/superpowers/superpowers-launcher/builds/103131460)), with automated deploys for all 5 supported platforms directly to GitHub! This very early [`v0.0.6` test release](https://github.com/superpowers/superpowers-launcher/releases/tag/v0.0.6) was entirely built and deployed by tagging a commit. No manual intervention!

## Developers documentation

 * The first version of the ["Extending Superpowers" page](http://docs.superpowers-html5.com/en/development/extending-superpowers) is now complete!
 * The new [development wiki](https://travis-ci.org/superpowers/superpowers-launcher/builds/103131460) has been created. 

We'll move the various development pages from the user documentation to the wiki.

## Open source asset packs

New repository is at https://github.com/sparklinlabs/superpowers-asset-packs, asset packs are now CC0-licensed!

![](https://raw.githubusercontent.com/sparklinlabs/superpowers-asset-packs/master/western-fps-2d/preview.png)

## Work in progress on drag'n'drop from asset tree view to scenes

Groundwork on `dnd-tree-view` to add support for tagging drag'n'drop events with metadata when dragging nodes outside of a tree view, as well as handling foreign objects being dragged into a tree view:

 * [Work on dnd-tree-view itself](https://github.com/sparklinlabs/dnd-tree-view/commit/4374cd9a4749f63805fc9861327b1680e36186fe)
 * [Updating `superpowers`](https://github.com/superpowers/superpowers/commit/6653fbc5b864d90963680ab407f47126155cf97c)
 * [Updating `superpowers-game`](https://github.com/superpowers/superpowers-game/commit/769ab3a45193e1e784d069f163193535769e94f4)

## Pull requests and other development news

 * [Superpowers](https://github.com/superpowers/superpowers/pulls?utf8=%E2%9C%93&q=is%3Apr+closed%3A%222016-01-15+..+2016-01-21%22)
   * Chinese translation
   * Updated Socket.IO to 1.4
 * [Superpowers Game](https://github.com/superpowers/superpowers-game/pulls?utf8=%E2%9C%93&q=is%3Apr+closed%3A%222016-01-15+..+2016-01-21%22)
   * Every commit or pull request are now checked for build errors by Travis
   * We now only insert `Behavior` 
 * Updated all Superpowers dependencies: we're now running TypeScript 1.7!
 * [Better command line behavior for `node server ...` with `yargs`](https://twitter.com/SuperpowersDev/status/689640710287572993)
 * [Updated the roadmap for v1.0 and beyond](http://docs.superpowers-html5.com/en/development/roadmap)

## Help wanted! ^_^

We have created lots of issues in the various repositories for planned features or bugs to fix. We'd love your help so if something tickles your fancy, comment and ask for guidance if needed. We'll be happy to get you up to speed!

 * https://github.com/superpowers/superpowers/issues
 * https://github.com/superpowers/superpowers-game/issues
 * https://github.com/superpowers/superpowers-common-plugins/issues