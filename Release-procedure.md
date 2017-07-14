Notes on how to do a release. Mostly for my own convenience.

Quick release (no substantial changes). With no updates to any of the build machines:

* Write release notes
* Bump `__version__`
* `git tag vx.y.z`
* `git push vx.y.z`
* On each VM (Win32, Linux32, Linux64, OSX64):
  * `git pull`
  * run `freezeScript.py`
  * wrap it up and place in shared folder
* Upload artefacts to Github
* Update links for Pyzo website
* `python setup.py register`
* `python setup.py sdist upload`

