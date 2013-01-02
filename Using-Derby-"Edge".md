Derby has a fairly spaced-out release cycle, and in order to keep up with the latest improvements, bug-fixes, and other-module compatibilities, some find it useful to depend on Derby "edge" in their app's `package.json`. This is poor practice in production deployments - instead your `package.json` dependencies should be version-specific to avoid compatibility issues; but if you're willing to live on the bleeding edge, follow this guide.

To use Derby edge, you specify the Github URL in package.json (see [Git URLs as Dependencies](https://npmjs.org/doc/json.html#Git-URLs-as-Dependencies)). You'll also want to use Racer's Github repo to keep Derby & Racer in sync. (If Racer is specified in your own package.json, Derby will bypass it's own frozen 0.3.13 Racer install in favor or your top-level Racer install, [see this discussion](https://github.com/codeparty/derby/issues/187#issuecomment-11714327))

Your package.json file will look like this (also see [this working example](https://github.com/lefnire/habitrpg/blob/master/package.json)):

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

**Edit**: Presently, you'll want to use use `"derby": "git://github.com/lefnire/derby#master"` until [this](https://github.com/codeparty/derby/issues/187) is fixed, and `"racer": "git://github.com/codeparty/racer#be4b807453"` until [this](https://github.com/codeparty/racer/commit/c4bd5fb44d97c4497f2a6c1a569526a0c8aa3a5f#commitcomment-2373304) is fixed.