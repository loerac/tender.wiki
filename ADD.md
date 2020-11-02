# Tender's Architecture Design Document (ADD)
Tender's ADD to illustrate the functionality of the back-end to front-end usage.

# Table of Contents
1.) [Host Session](https://github.com/loerac/tender/wiki/ADD#1-host-session)

2.) [Google Place API](https://github.com/loerac/tender/wiki/ADD#2-google-place-api)

3.) [User Interface](https://github.com/loerac/tender/wiki/ADD#3-user-interface)

4.) [Voting / Ranking](https://github.com/loerac/tender/wiki/ADD#4-voting--ranking)

## 1) Host Session
### 1.1) Creating a session
Each session that is created is done through a criteria;
* Type of establishment to eat
  - Restaurant
  - Cafe
  - Local
  - Bar
* Distance
  - How far away of a radius to search for
* Location
  - Users current location

After the criteria is filled out, a session is created and a key is given to the host to share with the others.

### 1.2) Session life span
Currently, the life span of a session entails of 10 minutes of usage. By the end of the results, if the users find that they don't like the results, they can opt to go again which will add 10 more minutes to the life span.

## 2) Google Place API
### 2.1) RESTful API
### 2.1.1) GET Methods
### 2.1.1.1) Google Places
Once the user creates a session, call the Google Place API based on the criteria in [Creating a Session](https://github.com/loerac/tender/wiki/Home/_edit#11-creating-a-session).

### 2.1.1.2) Share/Stored Places Data
Once the Google Place data is stored, share the results to others when they connect to the host session.

### 2.1.1.3) Place Images
When a new entry is displayed, return the images of the place.

### 2.1.2) PATCH Methods
### 2.1.2.1) Votes
Each vote from the user will be sent to the stored data.

### 2.2) Storing Data
The API gives a lot of details of the restaurants but we don't need all of it. Store the needed information into a dictionary;
```python
{
  ['NAME_OF_RESTAURANT']: {
    [{
      "location": <STRING>,
      "distance": <STRING>,
      "rating": <UINT>,
      "reviews": [<STRING>],
    }],
    "votes": <UINT>,
  }
}
```
Since some restaurants have multiple establishments in one location, we'll add the votes for each of the establishment to the one establishment name but keep an array of establishments with different data.

Pictures will also want to be stored, they will be stored in a separate location.

## 3) User Interface
TODO: Insert pictures
For each place;
* Display the images of the food
  - User can swipe or scroll on the food to see more images
* Location
* Distance away from host location
* Ratings
* Some reviews
* Two buttons for yuck (left) or yum (right)

## 4) Voting / Ranking
There is two methods of getting points per establishment;
* One point is by getting a yum vote
* One point is given based on the time it takes to vote yum
  - The start time is n seconds
  - For every x seconds the user waits to vote yum, the point value decrease by y
  - When the timer reaches zero (0), the yum vote will no longer be added


