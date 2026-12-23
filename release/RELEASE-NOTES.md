# Release notes for Plone 6.0.17.1

* Released: December 23rd, 2026
* Check the [release schedule](https://plone.org/download/release-schedule).
* Read the [upgrade guide](https://6.docs.plone.org/upgrade/index.html), explaining the biggest changes compared to 5.2.
* Canonical place for these [release notes](https://dist.plone.org/release/6.0.17.1/RELEASE-NOTES.md) and the full [packages changelog](https://dist.plone.org/release/6.0.17.1/changelog.txt).

If you want to jump straight in, here are some important links:

* With pip you can use the constraints file at [https://dist.plone.org/release/6.0.17.1/constraints.txt](https://dist.plone.org/release/6.0.17.1/constraints.txt)
* With Buildout you can use the versions file at [https://dist.plone.org/release/6.0.17.1/versions.cfg](https://dist.plone.org/release/6.0.17.1/versions.cfg), plus optionally [`versions-extra.cfg`](https://dist.plone.org/release/6.0.17.1/versions-extra.cfg) and [`versions-ecosystem.cfg`](https://dist.plone.org/release/6.0.17.1/versions-ecosystem.cfg).
* Use Docker image `plone-backend`.


## Last maintenance release

Plone 6.0.15 was the last regularly scheduled maintenance release of Plone 6.0.
Any newer releases are an exception for security reasons.

Plone 6.0 has had two years of maintenance support, and meanwhile Plone 6.1 and 6.2 are out. You are encouraged to upgrade.

All Plone 6 minor versions (6.0, 6.1, 6.2) get security support until 2027-12-31, 5 years after Plone 6.0.0 was released.
If Plone 7 is not out by that time, security support will be extended for 6.2 and higher.


## Highlights

Major changes since 6.0.17:

* `Zope`:
  * Zope 5.14.3 fixes [GHSA-j454-gm9v-h2x9](https://github.com/zopefoundation/Zope/security/advisories/GHSA-j454-gm9v-h2x9) (code injection via the `OFS.Uninstalled.Broken` class name) and [GHSA-v7x5-5c3h-6598](https://github.com/zopefoundation/Zope/security/advisories/GHSA-v7x5-5c3h-6598) (stored XSS via the title in the ZMI).
  * On Python 3.10 and higher, we upgrade to that Zope version, though we still extend the `versions.cfg` of Zope 5.13.
  * On Python 3.9 we keep using Zope 5.13: newer Zope versions are not compatible.
* `plone.app.standardtiles`: Pin version 3.2.4 on all Python versions.
  Previously on Python 3.9 we pinned 3.2.2, because 3.2.3 dropped support for Python 3.9, but in 3.2.4 this was restored.
* `docutils`:
  * Some security fixes, though Plone in its default settings is not affected.
    See [small discussion in PR](https://github.com/plone/buildout.coredev/pull/1168).
  * Note that this version is incompatible with the Sphinx version that Zope pins.
    If you actually use Sphinx, you need to either upgrade its version (and use Python 3.13), or downgrade `docutils`.


## Volto frontend

The default frontend for new Plone 6 sites is Volto. Latest release is [16.34.2](https://www.npmjs.com/package/@plone/volto/v/16.34.2).  See the [changelog](https://github.com/plone/volto/blob/16.34.2/CHANGELOG.md).
Note that this is a JavaScript frontend that you need to run in a separate process with NodeJS.

Also, existing Plone sites need some or more extensive changes to be upgraded before they can use the Volto Frontend. Please read the guide on [migrating from Plone Classic UI to Volto](https://6.docs.plone.org/backend/upgrading/version-specific-migration/migrate-to-volto.html).

Note that Volto 17, 18, and 19 are also available, and you can use them on Plone 6.0, but we will keep recommending Volto 16 by default.


## Classic UI

The HTML based and server side rendered UI that was present in Plone 5.2 and earlier major Plone releases is still available and has also been updated and improved upon in Plone 6.  Our documentation now refers to this frontend as 'Classic UI'.  Support for Classic UI is especially relevant for existing Plone sites which for whatever reason or requirements are not yet ready to be upgraded to the Volto frontend.


## Python compatibility

This release supports Python 3.9, 3.10, 3.11, 3.12, and 3.13.

Using Python 3.8 will fail.
Note that meanwhile Python 3.9 and 3.10 are out of security support.


## pip, buildout, setuptools

In Plone core we use these versions to install Plone:

```
packaging==25.0
pip==26.3; python_version > "3.9"
pip==26.0.1; python_version == "3.9"
setuptools==80.10.2
wheel==0.48.0
zc.buildout==4.2.0
```

In general you are free to use whatever versions work for you, but these worked for us.


## Installation

For installation instructions, see the [documentation](https://6.docs.plone.org/install/index.html).


## Issues

If you find any issues, please report them in the [main issue tracker](https://github.com/plone/Products.CMFPlone/issues).
