# The Hotfix Process

1. Create a new branch from `master` to `hotfix-{versionnumber}`.
   See [gitflow](https://nvie.com/posts/a-successful-git-branching-model/#hotfix-branches) for more details.

    ```shell
    git checkout -b hotfix-2.8.1 master
    ```
    
2. Bump version using `bumpversion patch && bumpversion release`
   (use [semver](http://semver.org/)).
   
   ```shell
   bumpversion patch && bumpversion release
   ```

   OPTIONAL: Sardana depends on Taurus, and the
   required version of Taurus may need to be bumped as well. Taurus and
   other dependencies are specified in: `setup.py` (requires list of
   strings) and `src/sardana/requirements.py` (`__requires__` dictionary
   and taurus.core value).

3. Apply or develop the Hotfix and commit your changes.

4. Modify the `CHANGELOG.md` (see [this](http://keepachangelog.com)) and ["What's new?"](https://sardana-controls.org/news.html) docs, and commit your changes.

5. Push the modifications to your fork and create a Pull Request [PR] to master branch.

6. Whenever the hotfix PR gets accepted into master two more actions needs to be done manually:
   * tag master with the hotfix version number e.g. `git tag -a 2.8.1` and push the tag to the upstream
   * the hotfix branch gets manually merged into develop and the version in develop branch get's bumped: `bumpversion patch`
