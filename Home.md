# The Tellurian

## Background and Overview
The Tellurian, meaning 'inhabitant of the earth', is an aggregate world news source where users can find and save breaking news stories from around the globe. Users can:
- Find a country using the search bar or selecting it on an interactive map
- See the most recent headlines associated with a selected country, and navigate to the news source (NYT) for further reading.
- See basic stats of a selected country, from languages spoken to currency to current population
- Save articles to their user profile for later 

The Tellurian is primarily built with the MERN stack: MongoDB, Express, React, and Node.


## Functionality and MVP
- Interactive globe will highlight selected country upon click and open two containers, one with basic country statistics and one with a headline index sourced from the NYT
- Users can bookmark articles for later reading, browse through an article by expanding it within the container, or click through to the NYT article page
- Real-time news sourcing through NYT API Key
- Countries with the most current breaking stories will be indicated visually
- Search bar available to aid users in locating countries of interest

## Technologies and Technical Challenges
The Tellurian uses MongoDB, Mongoose, Express, React, Redux, Node.js, AMCharts, Axios.
The Tellurian pulls data from the [New York Times API](https://developer.nytimes.com/docs/articlesearch-product/1/overview) (Semantic & Articles) and the [World Bank API](https://data.worldbank.org/).

Technical challenges include querying the NYT Articles API with a filter per country by implementing their Semantic API Key companion. We will use CCA2 country codes provided by both AM Charts maps and NYT response documents to match countries and display correct headlines.   


## Group Members and Work Breakdown
- Team-lead: Kevin Yieh
- Backend-lead: Wilson Li
- Frontend-lead: Becca Burten
- Flex: Donald Herndon

### October 5
  - KY: Interactive map will center upon click and upon search in Nav component
  - WL: Country statistics database properly seeds from World Bank, including Schema/Model/Show Route
  - BB: Assemble and style splash page with Frontend User Auth components
  - DH: Implement backend User Auth with Demo user, merging with frontend components
  
### October 6
  - KY: Integrating News API with map & animations for revealing Headlines Display and Stats Display
  - WL: Implementation of News API
  - BB: Assemble and style splash Headlines Display component
  - DH: Implement OAuth integration 
  
### October 7
  - KY: Continue integrating & testing NYT API, styling interactive map with country names
  - WL: Setup backend routes for Users to bookmark Headlines
  - BB: Continue work on Headlines Display, begin User Profile to display their bookmarked Headlines
  - DH: Assemble and style Stats Display component

### October 8
  - KY: Deploying to Heroku & testing
  - WL: Testing & seeding users
  - BB: Finalize stylizing
  - DH: Production ReadMe & AWS setup to integrate country flags