# RunningPoints

This will store the data collected by the running app.

* GpsCoordX - contains the GPS X coordinate
* GpsCoordY - contains the GPS Y coordinate
* Confidence (90% confidence that the actual location is within X meters of the given coordinate)
* Altitude - contains the altitude
* Speed - contains the measured speed (or perhaps a timestamp? Might be a better approach, since we may want to smooth speed across multiple points, and don’t want to incur a loss of precision)
* RoadId - contains the ID of the current road. The app will upload the name of the road, and it will be replaced with an ID by the data service
  * Maybe we can get the name of the road from OpenStreetMap
  * The SegmentId is probably enough to generate routes, but the RoadId will allow us to provide a bit more information during runs.
* UserId - ID of the user
* SegmentId - blank when uploaded - data service will assign a segment ID


# Segments

The idea here is to split up the tracked paths into equidistant segments, say 25 feet or 50 feet. Between ratings, associated user profiles, and usage, these segments should be able to be fed into a ML model to figure out which segments are used more (trails, neighborhoods, for example) and which ones are used less (freeways, major thoroughfares, for example) and based on the user's profile previous history, construct a path that is tailored to them.
  
* SegmentId - Unique ID for each segment
* Timestamp - the exact time the point was measured
* StartGpsX - contains the X coordinate for the starting point of the segment
* StartGpsY - contains the Y coordinate for the starting point of the segment
* StartAltitude - contains the starting altitude
* EndAltitude - contains the ending altitude
* AltitudeDelta - contains the delta of the altitude (computed field resulting from subtracting the ending altitude from the starting altitude)
* EndGpsX - contains the X coordinate for the ending point of the segment
* EndGpsY - contains the Y coordinate for the ending point of the segment
* RoadId - contains the ID of the road
* IsBlockedProbability - probability (between 0 and 1) that the segment cannot be used as a path.  This prevents one user from trolling the algorithm - the more people report it as blocked, the higher the probability.  We could also incorporate a weighting system that would give more weight to people who have done more ratings and have used the app more.
* AggregateRating - Aggregate of the user ratings - every time a user updates/adds a rating for a segment, this will be updated to reflect the updated system.  The aggregate will help keep performance optimal by not having to crunch the ratings every time a segment is analyzed.

# Roads

This will store info about the roads.  Hopefully the vast majority of the info can be scraped from various websites. The reason for not using those sites directly is because we'll need to combine multiple sources - GIS data, road APIs, etc., so caching locally might yield better performance.

* RoadId - the unique ID identifying each road
* RoadName - the name of the road
* RoadType - the type of the road - freeway, bike trail, unpaved trail, minor road, etc.
* Have a look at the [Metro trail schema](http://rlisdiscovery.oregonmetro.gov/metadataviewer/display.cfm?meta_layer_id=2404#Section5), as there are a few other data points we might want to capture/scrape.

# UserInputs

This will contain a place where users can provide input on the segments

* UserInputId - the unique ID for each rating
* SegmentId - the segment being rated
* UserId - the ID of the user
* Rating - the rating of the segment - between 0 and 5
* IsBlocked - mark the segment as inaccessible
* Comment - Comment about the segment