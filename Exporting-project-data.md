# ⚠️ Important!
The information on this page is not applicable to the latest version of the app.

👉 **For up-to-date data specifications, visit <https://data.design-awareness.com/> or the [associated repository](https://github.com/design-awareness/data).** 👈

---

You can export data from your projects in JSON format for use in other applications or to help you create new visualizations.

This page explains the configuration options available on the export page and the format of the exported data.

# Internal format
Tracking data is stored internally for each session as a set of on-off pairs by activity.
For example,

```js
[
  [ // on-off pairs for activity 1
    [905,3005], [4702,6805], [19205,21905], [23405,25105]
  ],
  [ // on-off pairs for activity 2
    [2405,5205], [17305,27005], [32405,34605]
  ],
  [ // on-off pairs for activity 3
    [3505,8605], [27806,30505], [33805,35105]
  ]
]
```

Timestamps are milliseconds since tracking began on the session (this number does not increment when tracking is paused).

# Export formats

When exporting, you have a choice between four different export formats:

## Raw on/off pairs

Exactly the same as the internal format for tracking data.

## Raw event timeline

This format is a single array of events, where each event is `[activityNumber, timestamp, onOrOff]`

The event timeline corresponding to the above example would be:
```js
[
  [0, 905, true],
  [1, 2405, true],
  [0, 3005, false],
  [2, 3505, true],
  [0, 4702, true],
  [1, 5205, false],
  [0, 6805, false],
  [2, 8605, false],
  [1, 17305, true],
  [0, 19205, true],
  [0, 21905, false],
  [0, 23405, true],
  [0, 25105, false],
  [1, 27005, false],
  [2, 27806, true],
  [2, 30505, false],
  [1, 32405, true],
  [2, 33805, true],
  [1, 34605, false],
  [2, 35105, false]
]
```

## State timeline (all)

State timelines contain the state of all activities at each point where the state changes, as pairs of `[timeline, state]`
where `state` is a array of booleans representing the state of each activity in the same order.

```js
[
  [0, [false, false, false]],
  [905, [true, false, false]],
  [2405, [true, true, false]],
  [3005, [false, true, false]],
  [3505, [false, true, true]],
  [4702, [true, true, true]],
  [5205, [true, false, true]],
  [6805, [false, false, true]],
  [8605, [false, false, false]],
  [17305, [false, true, false]],
  [19205, [true, true, false]],
  [21905, [false, true, false]],
  [23405, [true, true, false]],
  [25105, [false, true, false]],
  [27005, [false, false, false]],
  [27806, [false, false, true]],
  [30505, [false, false, false]],
  [32405, [false, true, false]],
  [33805, [false, true, true]],
  [34605, [false, false, true]],
  [35105, [false, false, false]]
]
```

## State timeline (active IDs)

This timeline format is similar to the previous, except the `state` is now a list of which activities are active starting at the given timestamp.

```js
[
  [0, []],
  [905, [0]],
  [2405, [0,1]],
  [3005, [1]],
  [3505, [1,2]],
  [4702, [1,2]],
  [5205, [0,2]],
  [6805, [2]],
  [8605, []],
  [17305, [1]],
  [19205, [0,1]],
  [21905, [1]],
  [23405, [0,1]],
  [25105, [1]],
  [27005, []],
  [27806, [2]],
  [30505, []],
  [32405, [1]],
  [33805, [1,2]],
  [34605, [2]],
  [35105, []]
]
```

# Additional options

The shape of your output JSON will vary based on the settings you select. In this documentation, `SessionData` refers to the appropriate data structure for a single session, which will depend on the "Format" you have selected as per the examples above.

## Combine sessions

If combine sessions is enabled, the sessions will be merged together into a single session. All timestamps will be in project time.

## Include session metadata

If enabled, session data will have the shape: (called `AnnotatedSessionData`)

```js
{
  "duration": number,  // session duration in ms
  "startTime": string, // ISO-formatted datetime
  "data": SessionData
}
```

Note: because tracking can be paused, adding an event's timestamp to the session `startTime` may not necessarily result in the exact event time. Exact event times are not currently recoverable based on the session data stored. New features or storage formats may be introduced to support this in the future—if you have a use-case requiring precise timestamps for activity events, please get in touch!

## Use project time
When disabled, timestamps restart at 0 for each session. When enabled, timestamps in a given session are increased by the total duration of all previous sessions to get the total project time.

## Activity set

### Don't export Activity Set

The activity set will not be included. Exported data will have the shape `SessionData[]` (or `AnnotatedSessionData[]` if "Include session metadata" is enabled)

### Group by activity

Exported data will have the shape:

```js
{
  "data": SessionData[] | AnnotatedSessionData[],
  "activitySet": {
    "name": string,
    "activities": {
      "code": string,
      "name": string,
      "description": string,
      "color": string
    }[]
  }
}
```

### Group by field

Exported data will have the shape:

```js
{
  "data": SessionData[] | AnnotatedSessionData[],
  "activitySet": {
    "name": string,
    "activityCodes": string[],
    "activityNames": string[],
    "activityDescriptions": string[],
    "colors": string[]
  }
}
```