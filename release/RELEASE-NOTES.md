# Release notes for Plone 6.2.4 (unreleased)

* Last updated: December 15th, 2026
* Check the [release schedule](https://plone.org/download/release-schedule).
* Read the [upgrade guide](https://6.docs.plone.org/backend/upgrading/version-specific-migration/upgrade-to-62.html), explaining the biggest changes compared to 6.1.
* Canonical place for these [release notes](https://dist.plone.org/release/6.2-dev/RELEASE-NOTES.md) and the full [packages changelog](https://dist.plone.org/release/6.2-dev/changelog.txt).

If you want to jump straight in, here are some important links:

* With pip you can use the constraints file at [https://dist.plone.org/release/6.2-dev/constraints.txt](https://dist.plone.org/release/6.2-dev/constraints.txt).  This includes the extra and ecosystem constraints, which are separate in the Buildout configs.
* With Buildout you can use the versions file at [https://dist.plone.org/release/6.2-dev/versions.cfg](https://dist.plone.org/release/6.2-dev/versions.cfg), plus optionally [`versions-extra.cfg`](https://dist.plone.org/release/6.2-dev/versions-extra.cfg) and [`versions-ecosystem.cfg`](https://dist.plone.org/release/6.2-dev/versions-ecosystem.cfg).
* Use Docker image `plone-backend`.


## Highlights

These are the main changes compared to 6.2.3:

* All security fixes from [Plone Security Hotfix 20261215](https://plone.org/security/announcements/plone-security-advisory-20261215).
* Add support for Python 3.15.
* Drop support for Python 3.10.
* `Zope`: update from 6.2 to 6.4, see https://zope.readthedocs.io/en/latest/changes.html
  Freeze security declarations when Zope has started. After this, no code can make more modules, classes or types accessible from restricted code, for example with allow_module or allow_class. Dangerous modules like os and subprocess that are fully accessible from restricted code are logged as a warning.
* `plone.restapi`: Updated support for blocks-based content to be compatible with the evolving support for the Plate editor in Aurora and volto-plate. Plate regions (stored with the `plate` block type and keyed by region name) are handled in the block visitor, the `SearchableText` indexer, and link integrity checks. The legacy `__somersault__` block type is deprecated. Add-ons can check for the new `plonerestapi-plate-regions` ZCML feature.


## Volto frontend

The default frontend for new Plone 6 sites is Volto.
Note that this is a JavaScript frontend that you need to run in a separate process with NodeJS.

Plone 6.2 is meant to be used with Volto 19.
Latest release is [19.8.3](https://www.npmjs.com/package/@plone/volto/v/19.8.3).  See the [changelog](https://github.com/plone/volto/blob/19.8.3/packages/volto/CHANGELOG.md).

Please have a look at the [upgrade guide](https://6.docs.plone.org/volto/upgrade-guide/index.html#upgrading-to-volto-19-x-x) for migration from Volto 18 to 19.


### Volto related changes in the Python backend since 6.2.3:

* `plone.volto`: Added Plone Aurora defaults for the `personal_tools` actions to the new `plone.volto:aurora` profile: Profile, Preferences, Site Setup and Log out now link to the URLs the Aurora Personal tools menu expects. Volto sites keep the defaults from the `plone.volto:default` profile.


## Blicca

The classic, HTML based and server-rendered frontend is here to stay, and it deserves a name that says so.
Formerly this was known as Classic UI, but we [renamed it to Blicca](https://community.plone.org/t/say-hello-to-blicca-plone-classic-ui-has-a-new-name/23037).
In Plone 6 Blicca is always included in the Python backend.
In Plone 7 we will make a clearer split for ease of maintenance and further development.


### Blicca related changes since 6.2.3:

* `plone.staticresources`: Update `mockup` from 5.6.10 to 5.6.15 (TinyMCE 8.9.3 security fix, Patternslib 9.11.1, Svelte 5.57.3).
  See also [`mockup` 5.6.15 changelog](https://github.com/plone/mockup/releases/tag/5.6.15) and earlier.
* `plonetheme.barceloneta`: `barceloneta-toolbar.css`: Scope CSS declarations.
  Scope the CSS for the `barceloneta-toolbar.css` file, so that its styles do not pollute the rest of the site.
  This way you can use `barceloneta-toolbar.css` in a site without Bootstrap or with a Bootstrap version other than 5 without breaking your site's design.


## Python compatibility

This release supports Python 3.11, 3.12, 3.13, 3.14, and 3.15.

This is the release that drops support for Python 3.10 and adds support for Python 3.15.


## pip, buildout, setuptools

In Plone core we use these versions to install Plone:

```
horse-with-no-namespace==20260202.0
pip==26.3
setuptools==84.2.1
wheel==0.48.0
zc.buildout==6.1.0
```

In general you are free to use whatever versions work for you, but these worked for us.


## Installation

For installation instructions, see the [documentation](https://6.docs.plone.org/install/index.html).


## Issues

If you find any issues, please report them in the [main issue tracker](https://github.com/plone/Products.CMFPlone/issues).
