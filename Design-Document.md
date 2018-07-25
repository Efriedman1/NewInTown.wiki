# New in Town
This app is for people who are in a new city for the first time. Most people don't know what's around them or what to do. This app allows you to select categories (i.e. restaurants, gyms, coffee shops, etc.) and relays a few of the top results. If you don't like them simply click 'generate new list' and receive new options.

## Audience
People who travel frequently and people who are in a new city for the first time. Just like I came to San Francisco for Make school for the first time and didn't really know any fun or interesting things around me.

## Experience
A user opens the app and is prompted to select categories of what they're interested in (i.e. restaurants, gyms, coffee shops, etc.). The user then clicks search and is presented with 2-3 options for each category. If they find options they like they can choose to view them on a map, or if they don't like them they can generate a new list. The user is then able to save their map view search for later reference.

# Technical
## Models
* **Use core data for data persistence**
* **Business Model**
* name - String
* location - String
* hours - Float
* rating - Float
* distance - Double

* **Categories**
* name - String

## Controllers

* **Main View Controller** (main page with categories)
* **Search View​ Controller** (lists potential places under the categories they selected)
* **Map View Controller** (displays desired places on a map for direction(MVP LINKS OUT TO GOOGLE MAPS APP))
* **Saved Searches View Controller** (displays a list of recently saved searches)

## Other
* Yelp Fusion API
* SwiftyJson

# Weekly Milestone
## Week 1 - Usable Build
* [List of tasks needed to be complete before you can start user testing]
* 7/25/18
* - Integrate Yelp fusion API
* - Pull category information from Yelp API to Main scene
* - Pull business information from Yelp API to Search scene
* 7/26/18
* - Display categories from yelp in Main scene view
* - Return and display search results from Yelp to Search scene
* 7/27/18
* - narrow down search results to 3
* 7/28/18
* - Allow user to save search results locally
* 7/29/18
* - Finish allowing user to save search results/reopen

## Week 2 - Finish Features
* [List of tasks to complete the implementation of features]
* 7/30/18
* - Make sure yelp categories and businesses searches working
* ​7/31/18
* - Fetch user location
* - Link out to maps app to view business locations
* 8/1/18
* - implement 'generate new list'
* 8/2/18
* - Continue working with yelp api, make sure everything works correctly
* 8/3/18
* - Make sure everything is working
* 8/4/18
* - Polish
* 8/5/18
* - Polish

