# Application Screens
## Discover

* **Teams**: the screen where the user can choose a competition/league and browse through the Clubs/Teams
* **Players**: the screen where the user can filter between all of the FIFA players. The filters are:
  * Sorting (ascending / descending)
  * Nationality
  * Position (either a list of positions, e.g. 'Any Midfielder')
  * OVR (Overall) range of the filtered players

<table>
  <tr>
    <td>Discover Teams</td>
    <td>Default Discover Players</td>
    <td>Discover Players - filtered</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover01.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player01.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player02.png" width=216 height=465></td>
  </tr>
 </table>

<table>
  <tr>
    <td>Filter Nationality</td>
    <td>Filter Positions</td>
    <td>Filtering results</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player_filters01.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player_filters02.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/discover_player_filters03.png" width=216 height=465></td>
  </tr>
 </table>

## Search

* **Search**: the screen where the user can search for players / clubs by their name. The max results are limited to 30 for each request.

<table>
  <tr>
    <td>Search 1</td>
    <td>Search 2</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/search_01.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/search_02.png" width=216 height=465></td>
  </tr>
 </table>

## Player and Team details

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
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/team_detail01.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/team_detail02.png" width=216 height=465></td>
    <td><img src="https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/player_detail01.png" width=216 height=465></td>
  </tr>
 </table>

> **NOTE**: The application features were reduced greatly from the initial plan. At the start, we wanted the app to be able to recommend new teams based on a chosen budget. For example, if you would start a 'Manager career' on FIFA with some amount of money, you would input the current team roster via the app. Then it would recommend players based on their skills and price. Due to *a lot* of work required for this feature we have omitted those requirements from the iOS App.

These are the original hand-drawn mocks:

![iOS Mocks](https://raw.githubusercontent.com/uzh-footm/iOS/master/assets/github/design_mocks.png)

# Implemented User Stories

* As a user, I want to browse different FIFA teams.
* As a user, I want to customize teams browsing by choosing a league/competition.
* As a user, I want to filter between all of the FIFA players. (nationality, position, OVR)
* As a user, I want to display detailed information about a Player.
* As a user, I want to display detailed information about a Team.
* As a user, I want to search for different teams and players by their name.