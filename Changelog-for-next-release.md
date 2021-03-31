To generate a changelog for the next release, use [scripts/dev_changelog.py](https://github.com/ManimCommunity/manim/blob/master/scripts/dev_changelog.py) under the root of the repository. You will need to generate a GitHub Personal Access Token (PAT) to use GitHub's API in the python script. You can do so (when logged in) here https://github.com/settings/tokens.

When you're ready with your PAT, ensure your local repo is up to date with upstream and tag the latest commit with the appropriate version using ``git tag vX.Y.Z HEAD``. With the tag ready, use the script as follows:

``python scripts/dev_changelog.py <Your-GitHub-PAT> vA.C.D..vX.Y.Z``

An example for the upcoming v0.5.0 release (at the time of writing):

``python scripts/dev_changelog.py <Your-GitHub-PAT> v0.4.0..v0.5.0``

This will automatically generate the changelog and place it in the appropriate directory. You may then bump the version number in ``pyproject.toml``, stage, and commit your changes.

With the new commit in place, update your tag with ``git tag -f v0.5.0 HEAD``. You can now make a PR/push the tag for release.