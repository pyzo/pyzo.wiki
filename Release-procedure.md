Notes on how to do a release. Mostly for my own convenience.

Quick release (no substantial changes). With no updates to any of the build machines:

* Write release notes
* Bump `__version__`
* `git tag vx.y.z`
* `git push vx.y.z`
* On each VM (Windows 7, Ubuntu 16.04, OS X 10.11):
  * `git pull`
  * run `freezeScript2.py`
  * wrap it up and place in shared folder
* Upload artefacts to Github
* Update links for Pyzo website
* `python setup.py sdist upload`

