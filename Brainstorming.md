# Data collection flow

1. User starts run
2. Data for the run is collected and stored locally
3. Once the run is finished, the data is sent as a JSON array to the data service
4. The data service assigns a thread per request and processes the array, associating the RoadId, adding in a new one if necessary (especially for unmarked trails), and generating any segments and associating the SegmentId.  The altitude can be verified by comparing it to a mapping service, as GPS devices are notoriously inaccurate
5.  The segments are sent back to the client, rendering on top of the map. 
6.  Somehow, the user will be able to select groups of segments and offer feedback - whether a segment is inaccessible, rating the segment, etc.
  1. This could be as simple as tapping the route at the point where the run got interesting (e.g. transition from road to trails)
  2. Inaccessible segments could be detected automatically. When the user deviates from the given route, we recalculate, and ask for clarification later (Did you decide to take a shortcut? Was the trail closed?)
  3. Other ratings to consider. How tired are you? Was the trail in good condition (e.g. dry and not muddy)?
7.  The ratings will be saved using the UserInput schema


# Running Flow

1. User will request a run for a certain distance (or time, or difficulty).
2. Use statistics for each user to pick a few points with a radius TBD that are likely to be rated highly.
3. Use the directions API to map out a route between the segments
4. Chunk the route into segments and run them through an algorithm to see what percentage are likely to be rated highly. 
5. If the predicted rating will be lower than expected, pick a few points close to the route and run it through the ML model again. 
6. Evolve the route until either an iteration limit is reached, or the predicted rating value is high enough
  1. If we are unable to generate a route, let the user know that more app training is needed (with an estimated of runs/miles left to train?).
7. Send the finalized route to the client
8. If the user deviates off-course, client will send start and end coordinates to service and the service will quickly attempt to come up with another model, using fewer iterations for better performance.
  1. We could also fail silently and treat it as a training run, with no additional guidance unless requested. Ask the user at the end of the run why they deviated.
9. At the end of the run, analyze the route and see if/where user deviated.  Ask to mark segment as blocked where user deviated, in case the user deviated due to an inaccessible trail.