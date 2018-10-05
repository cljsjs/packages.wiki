1. Remember to make the changes against your [up-to-date fork](https://help.github.com/articles/syncing-a-fork/) to avoid merge conflicts
2. Create a topic branch for your library rather than using the master branch
3. [Edit](https://github.com/cljsjs/packages/wiki/Creating-Packages#5-add-buildboot-and-readmemd-files) the files
    - If the upstream library has updated, update the `+lib-version+` on `build.boot` and set the build identifier part of `+version+` var (the part after dash) back to zero.
    - If you are only changing the Cljsjs packaging part, like externs, increment the build identifier.
4. Check library changelog or such for clues if the API has been changed
    - Update externs (if the API has changed)
        - If the externs are generated, it is probably a good idea to always generate them between major and minor versions (major.minor.patch).
        - If the generated extern doesn't contain notes how it was generated, this is a good time [add documentation](https://github.com/cljsjs/packages/wiki/Creating-Externs#document-the-extern-creation-process)
6. [Run package script locally](https://github.com/cljsjs/packages/wiki/Creating-Packages#7-install-your-package-locally-and-try-it-out) and test the package
    - If package uses latest Boot-cljsjs, also remember to commit `boot-cljsjs-checksum.edn` file
6. Commit with a message adhering to these [guidelines](https://github.com/cljsjs/packages/blob/master/CONTRIBUTING.md#commit-messages)
6. Create a [pull request](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) from your fork