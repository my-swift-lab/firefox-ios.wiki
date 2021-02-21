The New Tab experience for Activity Stream on iOS makes use of a Swift version of the [Ping Centre](https://github.com/mozilla/ping-centre) for sending data to our telemetry servers. 

All pings for the New Tab screen contain the following information ([source](https://github.com/mozilla-mobile/firefox-ios/blob/master/Client/Frontend/Home/ActivityStreamPanel.swift#L657)):

|  Field Name |  Type |  Description | Example |
|-------------|-------|--------------|---------|
| _app\_version_ |  _String_ | Version of Firefox for iOS | 7.0
| _build_  | String | Build number of Firefox for iOS  | 2431 |
| _locale_ | String | User's device locale | en_US |
| _release\_channel_| String | Release channel of the build is using | beta |

# Event Data 👉📱

There are two types of events we currently send:

- **Action** events are sent when a user interacts with an element on the New Tab page
- **Bad State** events are sent after we try to populate highlights with missing image/textual data

### Action Events

Action events add the following to the base event data:

|  Field Name |  Type |  Description |
|---|---|---|
| _event_  |  _String_ | The type of interaction the user invoked
| _page_  | _String_ | The panel the user was on (Only set to _NEW\_TAB_)  |
| _source_ | _String_ | The section/source of the event |
| _action\_position_| _Integer_ | Index of the item the user interacted with |

**event** can be one of the following ([source](https://github.com/mozilla-mobile/firefox-ios/blob/master/Client/Frontend/Home/ActivityStreamPanel.swift#L630)):

|  Field Name |  Description |
|-------------|--------------|
| _CLICK_ | Clicked/tapped an item on the New Tab panel
| _DELETE_ | Deleted an item from their top sites or highlights
| _DISMISS_ | Dismissed an item from their top sites or highlights
| _SHARE_ | Invoked the share menu from an item on the panel
| _NEW\_TAB_ | Opened a new tab using the selected item's link
| _NEW\_PRIVATE\_TAB_ | Opened a new private tab using the selected item's link
| _ADD\_BOOKMARK_ | Added item to bookmarks
| _REMOVE\_BOOKMARK_ | Removed item from bookmarks
| _REMOVE_ | Removed item from top sites
 

**source** reflects the section the event originated from: _TOP\_SITES_, _HIGHLIGHTS_, _HIGHLIGHTS\_INTRO_

## Bad State Events ❗️

Bad state events contain following ([source](https://github.com/mozilla-mobile/firefox-ios/blob/master/Client/Frontend/Home/ActivityStreamPanel.swift#L667)):

|  Field Name |  Type |  Description |
|-------|---|---|
| _event_  | _String_ | The type of interaction the user invoked |
| _page_   | _String_ | The panel the user was on (Only set to _NEW\_TAB_)  |
| _source_ | _String_ | The section/source of the event |

**source** and **page** have the same possible values as the **Action** events.

**events** can be one of the following: _MISSING\_METADATA\_IMAGE_, _MISSING\_FAVICON_

# Session Data 🕗

We currently only track sessions for the New Tab panel. The session is started when the panel appears and ends when the user navigates away from it. The ping is sent only when the session is ended. 

The only additional information we send is the **session_duration** measured in milliseconds.

