_This page is primarily for the maintainers of this repository._

To publish the new version of @kentico/kontent-cli npm package follow these steps:
1. Increase version in [package.json](https://github.com/Kentico/kontent-cli/blob/master/package.json) (used for tracking header too)
    * Follow the [Semantic versioning system](https://semver.org).
2. Create a pull request with the change
    * If you need to add new packages to the npm bundle - list them in [.npmignore](https://github.com/Kentico/kontent-cli/blob/master/.npmignore) file (with `!` prefix)
3. After the pull request is merged into the `master` branch Create a new GitHub release
    * **Use the semver version number as is set in the `package.json` file "tag version" and "release title"** - see existing releases
4. _After the successful release a new GitHub actions `publish-to-npm` is run and the new version is published automatically to [npm](https://www.npmjs.com/package/@kentico/kontent-cli)_

> If you have any problem, please contact the [code owners of this repository](https://github.com/Kentico/kontent-cli/blob/master/.github/CODEOWNERS).