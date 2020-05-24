The folder structure of the project as well as examples of how to run it can be found [here](https://github.com/uzh-footm/iOS). 

# Roadmap

* Features
* Architecture
* Continuous Integration

## Architecture

When it comes to choosing the architecture for an iOS application, these are the usual suspects:
* [MVC](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html) (Model View Controller)
* [MVVM](https://www.objc.io/issues/13-architecture/mvvm/) (Model View ViewModel)
* [MVVM-C](https://khanlou.com/2015/10/coordinators-redux/) (Model View ViewModel) - current standard, also used in Betterpick
* [VIPER](https://www.objc.io/issues/13-architecture/viper/) (View, Interactor, Presenter, Entity, and Routing) - a bit overkill for small to mid sized apps 🙂

**MVC** (also know as MassiveViewController) is the default option that Apple still recommends. However, this approach has been rather outdated compared to the others. It is true, that MVC is the simplest and also requires the least amount of code, however it makes the code very hard to test. Essentially, you don't have clear rules on how to separate business logic from the UI / data layer.

This is where **MVVM** comes in. MVVM Defines a ViewModel which is owned by the ViewControllers. This ViewModel updates the data layer and notifies the ViewController whenever it needs to redisplay something. This approach already gives us better Testing capabilities because the ViewControllers are only required to display the UI / present new controllers. Thus, all the network requests / data operations are separated.

However, the ViewControllers still have too much responsibilities. Namely, each ViewController should be able to live without knowing the context of other ViewControllers around itself. So a ViewController shouldn't be able to present a new ViewController directly. The presentation logic is moved to a *Coordinator*. **MVVM-C** allows the coordinators to decide on the Navigation / presentation hierarchy. The Coordinators *own* their ViewControllers and VCs can then later delegate back to the Coordinators that some action happened. If the Coordinator decides that this action should push a new ViewController, it does so. The action triggering ViewController doesn't know about this at all. 


> To be fair, obeying the rules of these architectures is not something you would want to do 100% of the time. For example, you could also create ViewModels for each `TableView` cell. However this would introduce a lot of unnecessary complexity to the code and in most simple cases it wouldn't help at all. In our project, the tableView cells didn't posess that much information, or didn't have to adapt dynamically to various user interactions so the ViewModels were left out. 

This covers our motivation for choosing MVVM-C.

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
    <td>Player filtering 1</td>
    <td>Player filtering 2</td>
    <td>Player filtering 3</td>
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
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/search01.png" width=270 height=584></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/search02.png" width=270 height=584></td>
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

![CI Pipeline](https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/ci_pipeline.png)

*NOTE: the gray commit is created on the developer's computer, the yellow ones are created by a Travis CI worker*