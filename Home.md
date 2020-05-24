The folder structure of the project as well as examples of how to run it can be found [here](https://github.com/uzh-footm/iOS). 

# Roadmap

* Architecture
* Features
* Continuous Integration

## Features

### Discover

* **Teams**: the screen where the user can choose a competition/league and browse through the Clubs/Teams
* **Players**: the screen where the user can filter between all of the FIFA players. The filters are:
  * Sorting (ascending / descending)
  * Nationality
  * Position (either a list of positions, e.g. 'Any Midfielder')
  * OVR (Overall) range of the filtered players

<table>
  <tr>
    <td>Discover Teams</td>
    <td>Discover Players</td>
    <td>Discover Players</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover01.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player01.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player02.png" width=270 height=584></td>
  </tr>
 </table>

<table>
  <tr>
    <td>Filter Nationality</td>
    <td>Filter Positions</td>
    <td>Filtering results</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player_filters01.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player_filters02.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player_filters03.png" width=270 height=584></td>
  </tr>
 </table>

### Search

* **Search**: the screen where the user can search for players / clubs by their name. The max results are limited to 30 for each request.

<table>
  <tr>
    <td>Search 1</td>
    <td>Search 2</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/search_01.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/search_02.png" width=270 height=584></td>
  </tr>
 </table>

### Player and Team details

* **Team Detail**: the screen where the user can see all the players and their positions for a given team
* **Player Detail**: the screen where the user can see information about a given player
  * This screen is shown if the user taps on a `PlayerPreview` model from search, club, or discover players

<table>
  <tr>
    <td>FC Zürich</td>
    <td>FC Lugano</td>
    <td>Thiago Silva</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/team_detail01.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/team_detail02.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/player_detail01.png" width=270 height=584></td>
  </tr>
 </table>

> **NOTE**: The application features were reduced greatly from the initial plan. At the start, we wanted the app to be able to recommend new teams based on a chosen budget. For example, if you would start a 'Manager career' on FIFA with some amount of money, you would input the current team roster via the app. Then it would recommend players based on their skills and price. Due to *a lot* of work required for this feature we have omitted those requirements from the iOS App.

These are the original hand-drawn mocks:

![iOS Mocks](https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/design_mocks.png)

## Continuous Integration

Travis was chosen as the CI tool in this project. **Motivation** for this decision was the fact that I was already familiar with Gitlab CI and also there aren't that many macOS compatible CI tools out there :). 

We needed a macOS CI because the build tool `xcodebuild` is only available on macOS.

After a lot of trial and error (as can be seen by the large amount of closed pull_requests), our CI pipeline/stages are the following:

1. **Test**: On a pull request that's targetting either `master` or the `develop` branch
  * This job pulls the latest commit from the branch it was called on. Then builds the app and runs the Unit and UITests.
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