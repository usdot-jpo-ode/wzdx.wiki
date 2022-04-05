April 04, 2022

## Meeting Information
### Objectives
* Continue discussion of outstanding GitHub issues.
* Review proposed approaches to modifying the specification through Pull Requests (PRs).
 
### Agenda
* Sign-in and Welcome
* Highlight PRs from Other Subgroups
* Review Implementation via Pull Requests
    * Recommend Unique Universal IDs for Road Events – [PR #278](https://github.com/usdot-jpo-ode/wzdx/pulls/278)
    * Rename road_event_feed_info for Consistency – [PR #268](https://github.com/usdot-jpo-ode/wzdx/pulls/268)
    * Use Boolean Properties for Location Verification – [PR #281](https://github.com/usdot-jpo-ode/wzdx/pulls/281)
* Discuss Issues
    * Event Status Values - [Issue #189](https://github.com/usdot-jpo-ode/wzdx/issues/189)
    * Clarify Usage of RoadEvent update_date - [Issue #184](https://github.com/usdot-jpo-ode/wzdx/issues/184)
    * Refactoring Relationships - [Issue #197](https://github.com/usdot-jpo-ode/wzdx/issues/197)
    * Mobile Work Zones - [Issue #125](https://github.com/usdot-jpo-ode/wzdx/issues/125)
* Action Items and Next Steps
 
### Materials
* Meeting presentation

## Minutes

### Highlight PRs from Other Subgroups
For those who haven't attended other subgroups, we wanted to highlight the PRs that those groups have created in case folks want to join in on discussion of those issues.

Change traffic sensor traffic data properties from Integer to Number value type – [PR #228](https://github.com/usdot-jpo-ode/wzdx/pulls/228)
* Change the average_speed_kph, occupancy_percent, and volume_vph properties type on the TrafficSensor and TrafficSensorLaneData objects from "integer" to "number"
* Change adds flexiblity when reporting these values

Add road_direction property to FieldDeviceCoreDetails – [PR #273](https://github.com/usdot-jpo-ode/wzdx/pulls/273)
* Add optional road_direction property (for named direction of a roadway) to the FieldDeviceCoreDetails object, which applies to every field device
* Move the "Direction" JSON Schema type definition to it's own JSON file and generalize its description and reference the moved "Direction" type from SwzDeviceFeed and RoadEventFeature schemas

Allow lane-level traffic sensor data without a defined road event – [PR #267](https://github.com/usdot-jpo-ode/wzdx/pulls/267)
* Change the conformance of the road_event_id property on the TrafficSensorLaneData object from Required to Optional.
* This makes the specification easier to implement by making the road_event_id optional 

Add is_moving to FieldDeviceCoreDetails – [PR #266](https://github.com/usdot-jpo-ode/wzdx/pulls/266)
* Add optional is_moving property to the FieldDeviceCoreDetails object to allow representing if a device is actively moving.
* `is_moving` was already a property of arrowboards - deprecate the existing is_moving property as the new is_moving property on the FieldDeviceCoreDetails should be used instead.

Our plan is to review all the pull requests for other subgroups so that folks are aware at a high-level, but if participants have any comments please reach out to the subgroup that put it together. 


### Recommend Universal Unique IDs for Road Events – [PR #278](https://github.com/usdot-jpo-ode/wzdx/pulls/278) 
* Currently, WZDx RoadEventFeature id is allowed to be any string. This makes it difficult to relate two road events or a road event with a field device because IDs may not be unique.
* A Universally Unique Identifier (UUID) is a 128-bit ID that guarantees uniqueness across time and space.
    * Example: 6ba7b810-9dad-11d1-80b4-00c04fd430c8
* To maintain backward compatibility, recommend using UUIDs
for RoadEventFeature IDs in v4.1.
* Add new property for human-readable road event name.
    * UUIDs are currently recommended for SwzDeviceFeed IDs
    * UUIDs could be required in a future major version of the spec (i.e. v5.0)

### Rename road_event_feed_info for Consistency – [PR #268](https://github.com/usdot-jpo-ode/wzdx/pulls/268)
* All three feeds in WZDx v4.0 both use the FeedInfo object, but it occurs on differently named properties
    * Not technically renaming, because we're deprecating the current property
* To maintain backwards compatibility, deprecate the `road_event_feed_info` property and add a `feed_info` property. Both could contain the FeedInfo object.
• Remove the `road_event_feed_info` property in a future major release

### Use Boolean Properties for Location Verification – [PR #281](https://github.com/usdot-jpo-ode/wzdx/pulls/281)
* Since there are only two "useful" EventStatus values and there's nothing else we're likely to add, this PR effectively replaces those properties with Booleans by adding new properties and deprecating the current ones 
* Deprecate the `beginning_accuracy` and `ending_accuracy` properties on the WorkZoneRoadEvent.
* Add new boolean properties to the WorkZoneRoadEvent to indicate if the work zone start and end position (first and last geometric coordinate pair, respectively) are based on actual reported data from a GPS-equipped device.
* Conditionally require either `beginning_accuracy`/`ending_accuracy` or new `is_start_position_verified`/`is_end_position_verified`.