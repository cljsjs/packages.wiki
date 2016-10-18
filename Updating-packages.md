1. Remember to make the changes against [up-to-date](https://help.github.com/articles/fork-a-repo/#keep-your-fork-synced) commit to avoid merge conflicts
2. Check library changelog or such for clues if the API has been changed
3. Update externs (if the API has changed)
    - If the externs are generated, it is probably a good idea to always generate them between major and minor versions (major.minor.patch).
    - If the generated extern doesn't contain notes how it was generated, this is a good time to add those: https://github.com/cljsjs/packages/wiki/Creating-Externs#document-the-extern-creation-process