This document is also in the main repo: https://github.com/ronyeh/simple-typescript-library/wiki/Developer-Guide/

[I'm a relative reference to a repository file](../blob/main/docs/DevelopersGuide.md)

# Clone

```bash
$> git clone git@github.com:ronyeh/simple-typescript-library.git
Cloning into 'simple-typescript-library'...
...
Receiving objects: 100%, done.

$> cd simple-typescript-library/

# Choose either gulp or grunt. This project works with either one!

# Install gulp
npm install --global gulp-cli

# Install grunt
npm install --global grunt-cli
```

This project exports a ES module, so our gulpfile / gruntfile use the `.cjs` file extension to indicate that it is a Common JS script.

As a result, we need to use our bash scripts `./grunt` and `./gulp` to provide the correct path to the config file.


# Build

# Use [release-it](https://www.npmjs.com/package/release-it) to Publish to NPM and Release to GitHub

xxxxx

# Manually Publish to NPM

```
$> npm publish
npm notice 📦  simple-typescript-library@0.0.1
npm notice === Tarball Contents ===
...
npm notice 192B  dist/a.js
npm notice 192B  dist/b.js
npm notice 320B  dist/index.js
npm notice 347B  index.html
npm notice 1.0kB package.json
npm notice === Tarball Details ===
npm notice name:          simple-typescript-library
npm notice version:       0.0.1
npm notice filename:      simple-typescript-library-0.0.1.tgz
...

This operation requires a one-time password.
Enter OTP: XXXXXXX
+ simple-typescript-library@0.0.1
```

https://www.npmjs.com/package/simple-typescript-library

# Manually Release to GitHub

xxxx