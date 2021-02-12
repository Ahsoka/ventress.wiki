## The Data
So before we can determine how to access the data, we first need to determine what data we even want to access.

In order to determine what data we want to access let us examine two things, what our data source is and what kinds of data we can access.

The data source is stats page of a given user in surviv.io.  For example, here is [the page](https://surviv.io/stats/turretaa12) for the statistics of my account.  If you click the link, you will notice two main data sources, the overall statistics about all or a certain subset of matches I have played, and detailed information about the matches I have played recently.  In this wiki page we be will focusing on accessing data for the **overall statistics** of the matches I have played.  See the image below for reference on what part of the page this is.
![Data on user from surviv.io/stats](https://user-images.githubusercontent.com/34612646/107722546-fb79fc00-6c93-11eb-8d87-33c71d923525.png)

## First Attempt
This is portion describes my first attempt and thought-process to solving this problem.  If you are not interested in this skip to the next section.

When first thinking about how to solve this problem, I initially thought I would need to web-scrape the surviv.io stats page of a given user in order to get the data I needed.

However, upon closer inspection of the HTML of the Surviv.io web page it become quite obvious that the HTML of the page **when first loaded** does not contain the information in question.  The information is actually loaded by some JavaScript which adds this HTML after the page is finished loading.

The reason this was an issue is because when making a `GET` request (the way in which I would be using to get access the data) only the initial HTML provided in the content of the `GET` request.  The previously mentioned JavaScript does not run and the HTML created by this JavaScript is never created.

## Reverse Engineering (part of) the Surviv.io API
Even though my initial attempt did not work it would open the door to much better approach: accessing the data directly from the Surviv.io API.  After analyzing the Surviv.io traffic using ChromeDev Tools I discovered an interesting `POST` request that being made to this URL `https://surviv.io/api/user_stats`.  Sure enough this `POST` request was the source of the data that was being fed into the JavaScript and creating the HTML that was not appearing the `GET` request mentioned in the previous section.

## Detailed Information on `https://surviv.io/api/user_stats`
As mentioned previously the request method must be a `POST` request.

### Request Payload
* `slug`: The username of the player you want to search for (ex. `slug`: `"turretaa12"`)

   **⚠ The username must be lowercase!**
* `interval`: The interval the statistics should encompass (ex. `interval`: `"alltime"`)

  Here are the possible options for this value:
  * `"all`" or `"alltime"` (for statistics of all games this user has ever played)
  * `"weekly"` (for statistics of all games this user has played in the past week)
  * `"daily"` (for statistics of all games this user has played in the past day)
* `mapIdFilter`: For statistics on a specific game mode (ex `mapFilterId`: `"-1"`)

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

### Request Response
When the request payload contains an invalid `slug` value or does not contain a `slug` argument the resulting response is `null`.

In most other cases the response can be expected to be the following:
* `slug`: [string] The username of the player you passed in the request payload in all lowercase
* `username`: [string] The username of the player you passed in the request payload **with proper capitalization**
* `player_icon`: [string] Presumably the URL for the player's icon (I am pretty sure this has been deprecated)
* `banned`: [boolean] Whether or not this player has been banned
* `wins`: [integer] Number of wins this player has
* `kills`: [integer] Number of kills this player has
* `games`: [integer] Number of games this player has played
* `kpg`: [decimal as string] Kills per game of this player
* `modes`: [array] Array of another JSON objects with data about statistics broken down by different modes (modes in this context refers to **solo**, **duos**, and **squads**)

  Each element of the array can be expect to have the following structure:
  * `teamMode`: [integer] Which mode this data corresponds to
     * `1`: **Solos**
     * `2`: **Duos**
     * `4`: **Squads**
  * `games`: [integer] Number of games player in this particular mode
  * `wins`: [integer] Number of wins this player has in this particular mode
  * `winPct`: [decimal as string] Percentage of games this players wins in this mode
  * `mostKills`: [integer] Most kills this player has gotten in this mode (in a single round)
  * `mostDamage`: [integer] Most amount of damage this player has dealt in this mode (in a single round)
  * `kpg`: [decimal as string] Kills per game this player gets in this mode
  * `avgDamage` [integer] Average amount of damage this player deals per game
  * `avgTimeAlive`: [integer] Average number of seconds this player is alive per game

In very isolated cases when making a `POST` request with certain headers/cookies the server can bug out a return a 500 response code. Make sure your `POST` requests don't contain any extra baggage in the form of unnecessary headers or cookies.  No special cookies or headers are needed to retrieve data from this API.