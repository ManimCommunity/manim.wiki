### Creating a release on GitHub
The process for creating a new release is documented [here](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/managing-releases-in-a-repository#creating-a-release). Increment the second decimal (v0.1.0->v0.2.0) for regular releases and the third (v0.1.0->v0.1.1) for bugfixes.

### Publish to PyPI (requires maintainer permissions on PyPI)
Run `git checkout <tag>` to switch to the tag you created when the release was created. Then run `poetry publish --build` to publish to PyPI. Finally, upload the `.tar.gz` file generated to GitHub Release Assets.

**Note:** You don't need to publish it manually it is done automatically. This documented to as an backup if that action fail.