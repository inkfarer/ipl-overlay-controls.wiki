`ipl-overlay-controls` generally follows [Semantic Versioning](https://semver.org/), meaning that releases are numbered using the `MAJOR.MINOR.PATCH` format:

- A major version will likely break compatibility with dependent graphics
- A minor version will introduce new functionality, and will work with existing graphics
- A patch version fixes issues.

To declare what dashboard version your bundle works with, add the `compatibleDashboardVersion` attribute in your bundle's `package.json` file. For info on declaring version ranges, refer to the readme for [semver on npm.](https://github.com/npm/node-semver#ranges)

After completing this setup process, the user will be warned about incompatible versions in the NodeCG console.