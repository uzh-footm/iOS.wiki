Motivation for choosing travis: Travis was chosen as the CI tool in this project. This decision was made because of the fact that I was already familiar with Gitlab CI and also there aren't that many macOS compatible and reliable CI tools out there. We've discussed using GitHub Actions, but the tool is fairly new compared to Travis so we didn't want to risk it.

Also, the macOS image on the CI is needed because the application's build tool `xcodebuild` is only available on macOS. This build tool is used for testing, screenshot generation and building.

## Stages
After a lot of trial and error with Travis (as can be seen by the large amount of closed pull requests), the CI pipeline/stages are the following:

1. **Test**: On a pull request that's targetting either `master` or the `develop` branch
  * This job pulls the latest commit from the branch it was called on. Then builds the app and runs the Unit and UITests.
  * NOTE: This stage also contained Linting via SwiftLint, prior to testing. However, for some reason the builds were failing on Travis. Thus this linting is only done on the developers mac. Another option would be to use [Danger](https://danger.systems) as an additional check while doing a PullRequest.

2. **Prepare new Release**: On a pull request that's targetting the `master` branch and the last commit message starts with 'Prepare release`
  * This job pulls the latest commit from the PR. 
  * Generates documentation.
  * Commits the new docs, example message: '[fastlane] Add Documentation'
  * Generates screenshots from the app for multiple devices.
  * Commits the new screenshots, example message: '[fastlane] Add Screenshots'
  * Commits '[fastlane] Allow release' (to trigger the next stage)
  * Push to the correct branch

3. **Upload new Release**: On a pull request that's targetting the `master` branch and the last commit message starts with '[fastlane] Allow release'
  * Build, codesign and upload a new release to the Apple Beta App Store (i.e. TestFlight)

4. **Finalize new Release**: On a push to master branch and the commit message starting with '[Release]'
  * This stage runs after a successful Merge to the master branch.
  * Tags the current build with an appropriate version from the commit. For instance, if the commit message was '[Release] v1.0.4b1337' the new tag would be 'v1.0.4b1337'
  * Deploys the `docs/src` folder to GitHub pages.

The following example shows the different branches whenever a new release should be built.

This entire process of Testing & Screenshot and Doc generating & Uploading is streamlined by this custom fastlane lane:

```bash
$ fastlane pr_release
```

![CI Pipeline](https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/ci_pipeline.jpg)

*NOTE: the gray commit is created on the developer's computer, the yellow ones are created by a Travis CI worker*