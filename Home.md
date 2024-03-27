Welcome to the dwv-react wiki!

For now the wiki is used to store unordered notes...

## Release
These are the steps needed to create a release.

### :construction: Prepare Master
1. checkout `master`: `git checkout master`
1. update: `git pull`
1. update the version number to '#.#.#' in `package.json`
1. commit: `git commit -a -m 'Release v#.#.#'`
1. push: `git push origin master`

### :rocket: Create Github release and publish demo
1. create a github release with the 'v#.#.#' tag on `master` 
(this will trigger the CI and create the stable build on the `gh-pages` branch
1. checkout `gh-pages`: `git checkout gh-pages`
1. update: `git pull`
1. zip the `demo/stable` folder and add it to the release assets

### :construction: Post steps
1. checkout `master`: `git checkout master`
1. update the version number to '#.#.#-beta.0' in `package.json`
1. commit: `git commit -a -m 'Bump version to v#.#.#-beta.0'`
1. push: `git push origin master`

:warning: Decoders are copied in the public folder, if they are updated in dwv they should also be updated here...