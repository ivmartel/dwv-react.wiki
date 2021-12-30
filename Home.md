Welcome to the dwv-react wiki!

For now the wiki is used to store unordered notes...

## Release
These are the steps needed to create a release.

### :construction: Prepare
1. checkout the `master` branch
1. in `package.json`:
   - update the version number
   - change the `homepage` to refer to `dwv-react/demo/stable`
1. commit and push to `master`

### :rocket: Create build and publish
1. create the github release (this will trigger the CI and create the stable build on the `gh-pages` branch)
1. checkout the `gh-pages` branch
1. zip the the `demo/stable` folder and add it to the release assets

### :construction: Post steps
1. checkout the `master` branch
1. in `package.json`:
   - update the version number
   - change the `homepage` to refer to `dwv-react/demo/trunk`
1. commit and push to `master`

:warning: Decoders are copied in the public folder, if they are updated in dwv they should also be updated here...