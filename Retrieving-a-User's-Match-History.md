This page will be structured much like [previous page](https://github.com/Ahsoka/ventress/wiki/Getting-Info-On-a-User's-Stats-in-Surviv.io).

## The Data
This page will focus on the **User's Match History**.  This data consists of all the user's recent matches in past week.  See the image below for reference on what data we are accessing:
![User's Match History](https://user-images.githubusercontent.com/34612646/107893271-07a5c980-6edf-11eb-8a68-7102644c1e7f.png)

## Detailed Information on `https://surviv.io/api/match_history`
As mentioned in the title of this section the URL for the retrieving a user's match history is `https://surviv.io/api/match_history`.  Like with the URL in the previous page the request to this URL must also be a `POST` request.

### What's The Oldest Match We Can Get?
After some minor testing with the API it appears that the oldest match history that can be retrieved is within 7 days.

### Request Payload
* `slug`: The username of the player you want to retrieve the match history for (ex. `slug`: `"turretaa12"`)

  **⚠ The username must be lowercase!**

* `offset`: The game which should be first in the request response. (ex. `offset`: `5`)

  For example, an `offset` of `0` means the most recent game should the be the first game in the response.  An `offset` of `10` means the tenth most recent game should be the first game in the response.

* `count`: The number of games that should be in the response (ex. `count`: `10`)

* `teamModeFilter`: Which team mode should the matches be for (ex. `teamModeFilter`: `1`)

  Possible options and what they represent:
  * `7`: All team modes
  * `1`: Solo
  * `2`: Duos
  * `4`: Squad

### Request Response
The request response will **always be an array**.  Even when there are no games the response will be an empty array and not a `null` response.

Each element of the array can be expected to have the following structure:
* `guid`: [string] Unique identifier for the game
* `region` [2 character string] What region the game was played in

  Possible values:
  * `na`: North America
  * `eu`: Europe
  * `as`: Asia
  * `sa`: South America
  * `kr`: Korea

  (note: these are only the ones I have uncovered so far and **there might be more**)

* `map_id`: [integer] The game mode of this game

  Possible options and what they represent:
  * `-1`: All modes
  * `0`: Normal
  * `1`: Desert
  * `2`: Woods
  * `3`: 50v50
  * `4`: Potato
  * `5`: Savannah
  * `6`: Halloween
  * `7`: Cobalt
  * `8`: Snow
  * `9`: Valentine
  * `10`: Saint Patrick
  * `11`: Eggsplosion
  * `13`: May 4th
  * `14`: 50v50 Last Sacrifice
  * `15`: Storm
  * `16`: Beach
  * `17`: Contact
  * `18`: Inferno

  (It is currently unknown what mode `12` corresponds to)

  It appears the values here correspond identically with `mapIdFilter` in the [request payload](https://github.com/Ahsoka/ventress/wiki/Getting-Info-On-a-User's-Stats-in-Surviv.io#request-payload) of the previous page.

* `team_mode`: [integer] What team mode this game was played

  Possible options and what they represent:
  * `1`: Solo
  * `2`: Duos
  * `4`: Squad

* `team_count`: [integer] Number of players on this player's team (can be number between 1 and 4, including 1 and 4)

* `team_total`: [integer] Total number of players/teams in this game

  This number will represent the total number of players in the game if this game is a solo game.  If this game is a duos or squads game this will represent the total number of teams.

* `end_time`: [string] Date and time when the player died in this match

* `time_alive`: [integer] Total time the player was alive in seconds in this match

* `rank`: [integer] Place this player placed in this match

* `kills`: [integer] Number of players this player killed this match

* `team_kills` [integer] Number of players this player's team killed (if the team mode of the game is solos this number will be equal to the `kills` number)

* `damage_dealt`: [integer] Total amount of damage this player dealt to other players in this match

* `damage_taken`: [integer] Total amount of damage inflicted on this player

