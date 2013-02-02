Derby has a fairly spaced-out release cycle, and in order to keep up with the latest improvements, bug-fixes, and other-module compatibilities, some find it useful to depend on Derby "edge" in their app's `package.json`. This is poor practice in production deployments - instead your `package.json` dependencies should be version-specific to avoid compatibility issues; but if you're willing to live on the bleeding edge, follow this guide.

To use Derby edge, you specify the Github URL in `package.json` (see [Git URLs as Dependencies](https://npmjs.org/doc/json.html#Git-URLs-as-Dependencies)). You'll also want to use Racer's Github repo to keep Derby & Racer in sync. (If Racer is specified in your own `package.json`, Derby will bypass it's own frozen 0.3.13 Racer install in favor or your top-level Racer install, [see this discussion](https://github.com/codeparty/derby/issues/187#issuecomment-11714327))

Edit your `package.json` to look like this (also see [this working example](https://github.com/lefnire/habitrpg/blob/master/package.json)):

```javascript
{
  ...
  "dependencies": {
    "derby": "git://github.com/codeparty/derby#master",
    "racer": "git://github.com/codeparty/racer#master",
  }
  ...
}
```
Then run `rm -rf node_modules/derby && npm install`.

**Windows users**, if you're having trouble see [this comment](https://github.com/codeparty/derby/issues/171#issuecomment-11859053).

###Creating New Projects
In order to use Edge for new projects with `derby new first-project`, you'll need to install Derby Edge globally `npm install -g git://github.com/codeparty/derby#master`, then edit your `package.json` as above. You may also hit some view binding syntax incompatibilities with new versions. Fogetaboutit - start with [Derby Boilerplate](https://github.com/switz/derby-boilerplate) instead, which will get you further faster.

###New Dom Bindings Syntax
When using Edge, the Dom syntax as outlined in Derby's documentation won't work. Derby made a recent change in dom syntax, see [this file](https://github.com/codeparty/derby-examples/blob/ef5ed8582aa61404c058045b05d3a2e0c0c74421/widgets/views/app/index.html) for the details.