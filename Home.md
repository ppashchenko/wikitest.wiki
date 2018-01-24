[1. Getting notification](#1)
* [1.1 List Of Notifications](#1.1)
* [1.2 Push notifications](#1.2)

[2. Types of notifications](#2)
* [2.1 Course pace status changed (fwiq_course_status_changed)](#2.1)
* [2.2 Area pace status changed (fiq_area_pace_status_changed)](#2.2)
* [2.3 Asset pace status changed (fiq_asset_pace_status_changed)](#2.3)
* [2.4 Task started (fiq_task_started)](#2.4)
* [2.5 Task finished (fiq_task_ finished)](#2.5)
* [2.6 Task pace changed (fiq_task_pace_changed)](#2.6)
* [2.7 Maintenance interfering play (fiq_maintenance_interfering_play)](#2.7)
* [2.8 Cart out off course (fiq_cart_out_off_course)](#2.8)
* [2.9 Cart rotation (fiq_cart_rotation)](#2.9)


<a name="1"></a>
# 1 Getting notifications

There are 2 ways to get notifications in iPhone application
* List Of Notifications
* Push Notifications

<a name="1.1"></a>
## 1.1 List Of Notifications
 
>Left menu -> Notifications

![](https://github.com/ppashchenko/wikitest/blob/master/images/Screen%20Shot%202018-01-17%20at%2012.07.10.png?raw=true)

It uses REST endpoint - GET {{url}}/events/searchByLoggedUser/byCourse?courseId=101&page=0&size=25

In response we get JSON array of event objects:
```javascript
{"content": [
        {
            "id": 471049,
            "type": "fiq_task_finished",
            "created": 1506338825339,
            "courseId": 101,
            "entityId": 950,
            "entityType": "Asset",
            "status": "OK",
            "payload": {
                "totalTime": "00:00:17",
                "timeZoneId": "America/New_York",
                "areaActiveStateChanged": true,
                "singleCourse": true,
                "canceled": true,
                "courseName": "Weston Golf Club",
                "areaId": 153,
                "areaName": "6th Tee Box",
                "assetId": 950,
                "assetName": "BabyGator #4",
                "startTime": "2017-09-25T11:26:47+00:00",
                "endTime": "2017-09-25T11:27:04.477+00",
                "courseId": 101,
                "taskId": 86238
            },
            "message": "BabyGator #4 canceled work on 6th Tee Box at 7:27 AM",
            "hide": false
        },
        {
            "id": 471047,
            "type": "fiq_task_started",
            "created": 1506338812409,
            "courseId": 101,
            "entityId": 950,
            "entityType": "Asset",
            "status": "OK",
            "payload": {
                "timeZoneId": "America/New_York",
                "areaActiveStateChanged": true,
                "singleCourse": true,
                "courseName": "Weston Golf Club",
                "taskType": "Unknown Task",
                "areaId": 153,
                "areaName": "6th Tee Box",
                "assetId": 950,
                "assetName": "BabyGator #4",
                "startTime": "2017-09-25T11:26:47+00:00",
                "taskBenchmark": "00:18:28.4",
                "resumed": false,
                "courseId": 101,
                "taskId": 86238
            },
            "message": "BabyGator #4 started work on 6th Tee Box at 7:26 AM",
            "hide": false
        }, 
        //etc.
     ]
}
```


The “payload” field is different for different types of notifications
Each notification row has an icon and 3 fields Title, Text and Time. The type of icon and content of these fields depends on notification - it describes in [chapter 2 Types of Notifications](#2).
Users with different role can see different set of type notifications in Notification List:

<a name="t1"></a>
**Table #1** _Roles and types of notification._

| # | Role           | Type of notification     |
| - |:--------------:| :-----------------------|
| 1 | FIQ_ADMIN      | fiq_task_finished,|
|   |                | fiq_task_started,|
|   |                | fiq_cart_out_off_course|
| 2 | CUSTOMER_ADMIN | fiq_area_pace_status_changed, |
|   |                | fiq_task_pace_changed,|
|   |                | fiq_asset_pace_status_changed,|
|   |                | fwiq_course_status_changed,|
|   |                | fiq_maintenance_interfering_play,|
|   |                | fiq_cart_out_off_course,|
|   |                | fiq_cart_rotation |
| 3 | MAINTENANCE    | fiq_area_pace_status_changed, 
|   |                | fiq_task_pace_changed,|
|   |                | fiq_maintenance_interfering_play,|
|   |                | fiq_cart_out_off_course |
| 4 | GOLF_PRO       | fiq_asset_pace_status_changed, |
|   |                | fwiq_course_status_changed,|
|   |                | fiq_cart_out_off_course,|
|   |                | fiq_cart_rotation |

<a name="1.2"></a>
## 1.2 Push Notifications
This type of notifications receive (BE->SNS->APNS->iPhone) instantly when an event happens

![](https://github.com/ppashchenko/wikitest/blob/master/images/Screen%20Shot%202018-01-17%20at%2013.52.23.png?raw=true)

Each push notification has Title and Alert fields. Content of these fields depends on notification - it describes in chapter 2 (Types of notifications)
.
### *Push notifications settings* 
iPhone user can enable push notifications from iPhone Settings->FairwayIQ or from FairwayIQ application. After installing app push notifications are disabled by default  and when user go to More->Notifications and toggle the switcher “All Notification” the alert with asking for enable push notification appears. Also user can enable or disable particular type of push notification using switchers in this screen. Users with different role can see different set of type notifications in More->Notifications ([see Table #1 above](#t1)). 

![](https://github.com/ppashchenko/wikitest/blob/master/images/Screen%20Shot%202018-01-17%20at%2014.47.49.png?raw=true)


REST endpoint to get Notifications settings:  GET {{url}}/users/notification

Response:
```javascript
{
    "enableCourseStatusNotifications": true,
    "enableAssetStatusNotifications": true,
    "enableCartRotationNotifications": true,
    "enableMaintenanceNotifications": true,
    "enableTaskFinishedNotifications": true,
    "enableNotifications": false,
    "enableTaskStartedNotifications": true,
    "enableCartOutOffCourseNotifications": false,
    "enableAreaPaceStatusNotifications": false,
    "enableTaskStatusNotifications": true // (it's missed on BE for now)
}
```

To change notifications setting call: PUT {{url}}/users/notification/\(type!)/\((enable ? "enable" : "disable"))?courseId=\(String(describing: course))

<a name="2"></a>
# 2. Types of notifications
<a name="2.1"></a>
## 2.1 Course pace status changed (fwiq_course_status_changed)
_**Roles:**_ CUSTOMER_ADMIN, GOLF_PRO

It happens in two cases:
* Course is playing behind benchmark. Course pace is more than 1 minute of benchmark - Alarm
* Course is ontime. Course pace is less or equal than benchmark. It happens after Alarm status - Ok

### 2.1.1 Course is playing behind benchmark 

_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 470528,
            "type": "fwiq_course_status_changed",
            "created": 1506279047295,
            "courseId": 101,
            "entityId": 101,
            "entityType": "Course",
            "status": "ALARM",
            "payload": {
                "currentCoursePaceSumInMillis": 14774000,
                "courseName": "Weston Golf Club",
                "currentPaceDeltaPositive": false,
                "previousPaceDeltaPositive": true,
                "currentCoursePaceDeltaInMinutes": 0,
                "courseId": 101,
                "singleCourse": true
            },
            "message": "Course is on time",
            "hide": false
  }
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-BEHIND.png?raw=true)

_**Title:**_ Course name (for example “Weston Golf Club”)

_**Text:**_ “Course Pace Changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Course Pace

_**Push notification:**_

JSON body of push notification example:

Single user:
```javascript
{
"aps" : {
            "title" : "Course Alert ",
       	    "alert" : "Course is playing 14  minutes  behind",   
       	    "sound" : "default"
   	},
   	"coursePayload" : {
	    "Id" : "470527",
            "courseId" : "101",
            "dateTime" : "",
            "Pace" : "",
            "currentCoursePaceDeltaInMinutes" : "",
            "isCoursePaceDeltaPositive" : ""
    	}
}
```
Multiple user:
```javascript
{
        "aps" : {
            "title" : "Course Alert ",
            "alert" : "Weston Golf Club is playing 14 minutes  behind",   
       	    "sound" : "default"
        },
        "coursePayload" : {
	    "Id" : "470527",
            "courseId" : "101",
            "dateTime" : "",
            "Pace" : "",
            "currentCoursePaceDeltaInMinutes" : "",
            "isCoursePaceDeltaPositive" : ""
        }
} 
```

### 2.1.2 Course is ontime

_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 470527,
            "type": "fwiq_course_status_changed",
            "created": 1506279011287,
            "courseId": 101,
            "entityId": 101,
            "entityType": "Course",
            "status": "OK",
            "payload": {
                "currentCoursePaceSumInMillis": 14737000,
                "courseName": "Weston Golf Club",
                "currentPaceDeltaPositive": true,
                "previousPaceDeltaPositive": false,
                "currentCoursePaceDeltaInMinutes": 0,
                "courseId": 101,
                "singleCourse": true
            },
            "message": "Course is playing 0 minutes  behind",
            "hide": false
   }
```
_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-ON_TIME.png?raw=true) 

_**Title:**_ Course name (for example “Weston Golf Club”)

_**Text:**_ “Course Pace Changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Course Pace

_**Push notification:**_

JSON body of push notification example:

Single user:
```javascript
{
        "aps" : {
             "title" : "Course Alert ",
       	     "alert" : "Course is ontime",   
       	     "sound" : "default"
   	},
   	"coursePayload" : {
             "Id" : "470527",
             "courseId" : "101",
             "dateTime" : "",
             "Pace" : "",
             "currentCoursePaceDeltaInMinutes" : "",
             "isCoursePaceDeltaPositive" : ""
    	}
}
```

Multiple user
```javascript
{
         "aps" : {
             "title" : "Course Alert ",
       	     "alert" : "Weston Golf Club is ontime",
             "sound" : "default"
         },
         "coursePayload" : {
	     "Id" : "470527",
             "courseId" : "101",
             "dateTime" : "",
             "Pace" : "",
             "currentCoursePaceDeltaInMinutes" : "",
             "isCoursePaceDeltaPositive" : ""
         }
} 
```

<a name="2.2"></a>
## 2.2 Area pace status changed (fiq_area_pace_status_changed)

_**Roles:**_ MAINTENANCE, CUSTOMER_ADMIN

It happens in two cases:
* An area pace is more than (5-10) minutes of benchmark - Warning
* An area pace is equal or more than 10 minutes of benchmark - Alarm

### 2.2.1 An area pace is more than 20% of benchmark - Warning 

_**List Of Notifications**_

JSON event object in Response example:
```javascript
{
            "id": 572793,
            "type": "fiq_area_pace_status_changed",
            "created": 1512415496878,
            "endTime": 1512415536720,
            "courseId": 101,
            "entityId": 180,
            "entityType": "GeofenceArea",
            "status": "WARNING",
            "payload": {
                "benchmarkInMilliseconds": 3166300,
                "taskType": "Spraying",
                "areaId": 180,
                "areaName": "14th Fairway",
                "assetId": 7686,
                "paceStatus": "WARNING",
                "courseId": 101,
                "paceInMilliseconds": 3731688.234
            },
            "message": "14th Fairway area pace status has been changed to warning by Toro Sprayer #1250",
            "assetId": 7686,
            "hide": false
}
```
_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-DELAYED.png?raw=true) 

_**Title:**_ Area name (for example “14th Fairway”)

_**Text:**_ “Pace status changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Area Profile

_**Push notification**_

JSON body of push notification example:

Single user:
```javascript
{
        "aps" : {
            "title" : "Area Alert ",
       	    "alert" : "14th Fairway is behind benchmark by 14 minutes",   
       	    "sound" : "default"
   	},
   	"areaPayload" : {
            "id" : "",
	    "areaId" : "",
	    "courseId" : "",
	    "dateTime" : "",
	    "paceStatus" : "",
	    "taskType" : "",
	    "paceInMilliseconds" : "",
	    "benchmarkInMilliseconds" : ""
    	}
}
```

Multiple user:
```javascript
{
        "aps" : {
            "title" : "Area Alert ",
       	    "alert" : "14th Fairway is behind benchmark by 14 minutes on course Weston Golf Club",   
       	    "sound" : "default"
        },
        "coursePayload" : {
	    "id" : "",
	    "areaId" : "",
	    "courseId" : "",
	    "dateTime" : "",
	    "paceStatus" : "",
	    "taskType" : "",
	    "paceInMilliseconds" : "",
	    "benchmarkInMilliseconds" : ""
        }
} 
```
 
### 2.2.2 An area pace is more than 50% of benchmark - Alarm 

_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 572796,
            "type": "fiq_area_pace_status_changed",
            "created": 1512415536724,
            "endTime": 1512416592955,
            "courseId": 101,
            "entityId": 180,
            "entityType": "GeofenceArea",
            "status": "ALARM",
            "payload": {
                "benchmarkInMilliseconds": 3166300,
                "taskType": "Spraying",
                "areaId": 180,
                "areaName": "14th Fairway",
                "assetId": 7686,
                "paceStatus": "ALARM",
                "courseId": 101,
                "paceInMilliseconds": 3771734.762
            },
            "message": "14th Fairway area pace status has been changed to alarm by Toro Sprayer #1250",
            "assetId": 7686,
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-BEHIND.png?raw=true) 

_**Title:**_ Area name (for example “14th Fairway”)

_**Text:**_ “Pace status changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Area Profile

_**Push notification:**_

JSON body of push notification example:

Single user:
```javascript
{
        "aps" : {
             "title" : "Area Alert ",
       	     "alert" : "14th Fairway is behind benchmark by 14 minutes",   
             "sound" : "default"
   	},
   	"areaPayload" : {
            "id" : "",
	    "areaId" : "",
	    "courseId" : "",
	    "dateTime" : "",
	    "paceStatus" : "",
	    "taskType" : "",
	    "paceInMilliseconds" : "",
	    "benchmarkInMilliseconds" : ""
    	}
}
```

Multiple user:
```javascript
{
        "aps" : {
            "title" : "Area Alert ",
       	    "alert" : "14th Fairway is behind benchmark by 14 minutes on course Weston Golf Club",   
       	    "sound" : "default"
        },
        "coursePayload" : {
	    "id" : "",
	    "areaId" : "",
	    "courseId" : "",
	    "dateTime" : "",
	    "paceStatus" : "",
	    "taskType" : "",
	    "paceInMilliseconds" : "",
	    "benchmarkInMilliseconds" : ""
       }
} 
```

<a name="2.3"></a>
## 2.3 Asset pace status changed (fiq_asset_pace_status_changed)

_**Roles:**_ CUSTOMER_ADMIN, GOLF_PRO

It happens when:
* An asset pace is more than (1-5) minutes of benchmark - Warning (Behind) 
* An asset pace is equal or more than 5 minutes of benchmark - Alarm - (Delayed)
* An asset is on pace - Ok

### 2.3.1 An asset pace is more than 20% of benchmark - Warning
 
_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 537845,
            "type": "fiq_asset_pace_status_changed",
            "created": 1508690431684,
            "courseId": 101,
            "entityId": 4245,
            "entityType": "Asset",
            "status": "WARNING",
            "payload": {
                "startHoleNumber": 1,
                "previousPaceStatus": "ON_TIME",
                "assetId": 4245,
                "timeZoneId": "America/New_York",
                "currentPaceStatus": "DELAYED",
                "isPlayingInOrder": true,
                "assetName": "J. Noone",
                "startTime": "2017-10-22T13:10:08+00:00",
                "courseId": 101,
                "assetType": "Player"
            },
            "message": "Player J. Noone is slowing down. Player started on 1 at 9:10 AM",
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-DELAYED.png?raw=true) 

_**Title:**_ “Asset” + Asset name (for example “Cart 25”)

_**Text:**_ “Asset Pace Changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Asset Profile

_**Push notification:**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Asset Alert ",
       	    "alert" : "Player J. Noone is slowing down. Player started on 1 at 9:10 AM",   
       	    "sound" : "default"
   	},
   	"assetPayload" : {
            "Id" : "",
            "courseId" : "",
            "assetId" : "",
            "dateTime" : "",
            "paceStatus" : ""
        }
}
```

### 2.3.2 An asset pace is more than 50% of benchmark - Alarm

_**List Of Notifications:**_

JSON event object in Response example:

```javascript
{
            "id": 537840,
            "type": "fiq_asset_pace_status_changed",
            "created": 1508690012608,
            "courseId": 101,
            "entityId": 2582,
            "entityType": "Asset",
            "status": "ALARM",
            "payload": {
                "startHoleNumber": 1,
                "previousPaceStatus": "ON_TIME",
                "assetId": 2582,
                "timeZoneId": "America/New_York",
                "currentPaceStatus": "BEHIND",
                "isPlayingInOrder": true,
                "assetName": "Cart 25",
                "startTime": "2017-10-22T12:56:58+00:00",
                "courseId": 101,
                "assetType": "Cart"
            },
            "message": "Cart Cart 25 is playing behind. Cart started on 1 at 8:56 AM",
            "hide": false
  }
```

_**Push notification:**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Asset Alert ",
       	    "alert" : "Cart Cart 25 is playing behind. Cart started on 1 at 8:56 AM",   
       	    "sound" : "default"
   	},
   	"assetPayload" : {
            "Id" : "",
            "courseId" : "",
            "assetId" : "",
            "dateTime" : "",
            "paceStatus" : ""
       }
}
```
_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-BEHIND.png?raw=true) 

_**Title:**_ “Asset” + Asset name (for example “Cart 25”)

_**Text:**_ “Asset Pace Changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Asset Profile


### 2.3.3 An asset is on pace - Ok

_**List Of Notifications:**_

JSON event object in Response example:

```javascript
{
            "id": 537825,
            "type": "fiq_asset_pace_status_changed",
            "created": 1508688662387,
            "courseId": 101,
            "entityId": 2582,
            "entityType": "Asset",
            "status": "OK",
            "payload": {
                "startHoleNumber": 1,
                "previousPaceStatus": "BEHIND",
                "assetId": 2582,
                "timeZoneId": "America/New_York",
                "currentPaceStatus": "ON_TIME",
                "isPlayingInOrder": true,
                "assetName": "Cart 25",
                "startTime": "2017-10-22T12:56:58+00:00",
                "courseId": 101,
                "assetType": "Cart"
            },
            "message": "Cart Cart 25 is now on pace. Cart started on 1 at 8:56 AM",
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-ON_TIME.png?raw=true) 

_**Title:**_ “Asset” + Asset name (for example “Cart 25”)

_**Text:**_ “Asset Pace Changed”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Asset Profile

_**Push notification:**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Asset Alert ",
       	    "alert" : "Cart Cart 25 is now on pace. Cart started on 1 at 8:56 AM",   
       	    "sound" : "default"
   	},
   	"assetPayload" : {
            "Id":"",
            "courseId":"",
            "assetId":"",
            "dateTime":"",
            "paceStatus":""
       }
}
```
<a name="2.4"></a>
## 2.4 Task started (fiq_task_started)

_**Roles:**_ FIQ_ADMIN

It happens when task for an asset was started or resumed

_**List Of Notifications:**_
JSON event object in Response example:
```javascript 
{
            "id": 612384,
            "type": "fiq_task_started",
            "created": 1516128710438,
            "courseId": 101,
            "entityId": 957,
            "entityType": "Asset",
            "status": "OK",
            "payload": {
                "timeZoneId": "America/New_York",
                "estimatedEnd": 1516129573000,
                "taskTimeMinutes": 0.107928783333333,
                "isNew": true,
                "areaActiveStateChanged": false,
                "fuelSpent": null,
                "singleCourse": true,
                "courseName": "Weston Golf Club",
                "taskType": "Unknown Task",
                "areaId": 157,
                "areaName": "8th Tee Box",
                "assetId": 957,
                "name": "Unknown Task",
                "assetName": "WaterCart #2",
                "startTime": "2018-01-16T18:51:43+00:00",
                "taskBenchmark": "00:14:30",
                "resumed": false, // can be true
                "courseId": 101,
                "taskId": 122363
            },
            "message": "WaterCart #2 started work on 8th Tee Box at 1:51 PM",
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/menu-bottom-mower-active.png?raw=true)  (if assigment type is Mower or Equipment ) or ![](https://github.com/ppashchenko/wikitest/blob/master/images/menu-bottom-staff-active.png?raw=true) (if assigment type is Staff)
 
_**Title:**_ Asset name (for example “WaterCart #2”)

_**Text:**_ “started work on ” (or “resumed work on” depends on payload.resumed)  + Area Name (for example “8th Tee Box”) 

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Asset Profile

_**Push notification:**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Task Alert",
       	    "alert" : "WaterCart #2 started(resumed) work on 8th Tee Box at 1:51 PM",   
       	    "sound" : "default"
   	},
   	"taskPayload" : {
            "Id" : "",
            "assetId" : "",
            "areaId" : "",
            "courseId" : "",
            "dateTime" : ""
         }
}
```
<a name="2.5"></a>
## 2.5 Task finished (fiq_task_finished)

_**Roles:**_ FIQ_ADMIN

It happens when task for an asset was finished or canceled

_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 572942,
            "type": "fiq_task_finished",
            "created": 1512476916748,
            "courseId": 101,
            "entityId": 957,
            "entityType": "Asset",
            "status": "OK",
            "payload": {
                "totalTime": "00:00:44",
                "timeZoneId": "America/New_York",
                "estimatedEnd": 1512478784913,
                "isNew": false,
                "areaActiveStateChanged": true,
                "fuelSpent": null,
                "singleCourse": true,
                "canceled": true, // can be false
                "courseName": "Weston Golf Club",
                "areaId": 160,
                "areaName": "9th Fairway",
                "assetId": 957,
                "name": "Unknown Task",
                "assetName": "WaterCart #2",
                "startTime": "2017-12-05T12:27:52+00:00",
                "endTime": "2017-12-05T12:28:36.066+00",
                "courseId": 101,
                "taskId": 111456
            }
	"message": "WaterCart #2 canceled work on 9th Fairway at 7:28 AM",
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/menu-bottom-mower-active.png?raw=true)  (if assigment type is Mower or Equipment ) or ![](https://github.com/ppashchenko/wikitest/blob/master/images/menu-bottom-staff-active.png?raw=true) (if assigment type is Staff)
 
_**Title:**_ Asset name (for example “WaterCart #2”)

_**Text:**_ “finished work on ” (or “canceled work” depends on payload.canceled)  + Area Name (for example “8th Tee Box”) 

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Asset Profile

_**Push notification**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Task Alert",
       	    "alert" : "WaterCart #2 finished(canceled) work on 8th Tee Box at 1:51 PM",   
       	    "sound" : "default"
   	},
   	"taskPayload" : {
            "Id":"",
            "assetId":"",
            "areaId":"",
            "courseId":"",
            "dateTime":"",
            "totalTime":""
       }
}
```

<a name="2.6"></a>
## 2.6 Task pace changed (fiq_task_pace_changed)

_**Roles:**_ CUSTOMER_ADMIN, MAINTENANCE

It happens when:
* asset is behind current schedule by more than (5-10) minutes on an area doing a task - Warning
* asset is behind current schedule by more than 10 minutes on an area doing a task - Alarm

### 2.6.1 An asset is behind current schedule by more than 5 minutes on an area doing a task - Warning

_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 572794,
            "type": "fiq_task_pace_changed",
            "created": 1512415497015,
            "endTime": 1512415536877,
            "courseId": 101,
            "entityId": 19977,
            "entityType": "Task",
            "status": "WARNING",
            "payload": {
                "benchmarkInMilliseconds": 3166300,
                "taskType": "Spraying",
                "areaId": 180,
                "areaName": "14th Fairway",
                "assetId": 7686,
                "paceStatus": "WARNING",
                "courseId": 101,
                "paceInMilliseconds": 3731688.234,
                "taskId": 19977
            },
            "message": "Toro Sprayer #1250 is behind current schedule by {benchmarkPaceDelta} minutes on area 14th Fairway doing Spraying",
            "assetId": 7686,
            "taskId": 19977,
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-DELAYED.png?raw=true) 

_**Title:**_ Asset name (for example “Toro Sprayer #1250”)

_**Text:**_ "is behind schedule by {payload.paceInMilliseconds to minutes} minutes on area {payload.areaName}”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Area Profile

_**Push notification:**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Task Alert",
       	    "alert" : "Toro Sprayer #1250 is behind current schedule by 17 minutes on area 14th Fairway doing Spraying",   
       	    "sound" : "default"
   	},
   	"taskPayload" : {
            "Id":"",
            "assetId":"",
            "areaId":"",
            "courseId":"",
            "dateTime":"",
            "totalTime":""
       }
}
``` 
 
### 2.6.2 An asset is behind current schedule by more than 10 minutes on an area doing a task - Warning

_**List Of Notifications:**_

JSON event object in Response example:
```javascript
{
            "id": 572797,
            "type": "fiq_task_pace_changed",
            "created": 1512415536881,
            "endTime": 1512416592959,
            "courseId": 101,
            "entityId": 19977,
            "entityType": "Task",
            "status": "ALARM",
            "payload": {
                "benchmarkInMilliseconds": 3166300,
                "taskType": "Spraying",
                "areaId": 180,
                "areaName": "14th Fairway",
                "assetId": 7686,
                "paceStatus": "ALARM",
                "courseId": 101,
                "paceInMilliseconds": 3771734.762,
                "taskId": 19977
            },
            "message": "Toro Sprayer #1250 is behind current schedule by {benchmarkPaceDelta} minutes on area 14th Fairway doing Spraying",
            "assetId": 7686,
            "taskId": 19977,
            "hide": false
}
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-BEHIND.png?raw=true) 

_**Title:**_ Asset name (for example “Toro Sprayer #1250”)

_**Text:**_ "is behind schedule by {payload.paceInMilliseconds to minutes} minutes on area {payload.areaName}”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Area Profile

_**Push notification:**_

JSON body of push notification example:

For a single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Task Alert",
       	    "alert" : "Toro Sprayer #1250 is behind current schedule by 62 minutes on area 14th Fairway doing Spraying",   
       	    "sound" : "default"
   	},
   	"taskPayload" : {
            "Id" : "",
            "assetId" : "",
            "areaId" : "",
            "courseId" : "",
            "dateTime" : "",
            "totalTime" : ""
       }
}
```

<a name="2.7"></a> 
## 2.7 Maintenance interfering play (fiq_maintenance_interfering_play)

_**Roles:**_ CUSTOMER_ADMIN, MAINTENANCE

It happens when a maintenance interfering play - Warning. When hole is played and maintenance asset is entering.

_**List Of Notifications:**_

JSON event object in Response example:
```javascript 
{
            "id": 574878,
            "type": "fiq_maintenance_interfering_play",
            "created": 1512579843962,
            "courseId": 101,
            "entityId": 101,
            "entityType": "Asset",
            "status": "WARNING",
            "payload": {
                "assetId": 956,
                "holeName": "Hole #9",
                "assetName": "WaterCart #1",
                "courseId": 101
            },
            "message": "WaterCart #1 is interfering play on Hole #9",
            "hide": false
 }
```

_**Notification Icon:**_ ![](https://github.com/ppashchenko/wikitest/blob/master/images/pace-DELAYED.png?raw=true) 

_**Title:**_ Asset name (for example “WaterCart #1”)

_**Text:**_ "is interfering play on Hole  {payload.holeName}”

_**Time:**_ Field “created” from JSON event object with course time zone correction

_**Displayed screen after tapping event row:**_ Hole

 
_**Push notification:**_

JSON body of push notification example:
 
Single user:
```javascript
{
        "aps" : {
            "title" : "Maintenance interfering play",
       	    "alert" : "WaterCart #1 is interfering play on Hole #9",   
       	    "sound" : "default"
   	},
   	"maintenanceInterferingPayload" : {
            "courseId":"",
            "assetId":"",
            "assetName":"",
            "holeName":""
        }
}
```
Multiple user:
```javascript
{
        "aps" : {
            "title" : "Maintenance interfering play",
       	    "alert" : "WaterCart #1 is interfering play on Hole #9 at course Weston Golf Club",   
       	    "sound" : "default"
        },
        "maintenanceInterferingPayload" : {
            "courseId" : "",
            "assetId" : "",
            "assetName" : "",
            "holeName" : ""
       }
}
```

<a name="2.8"></a>
## 2.8 Cart out off course (fiq_cart_out_off_course)

_**Roles:**_ FIQ_ADMIN, CUSTOMER_ADMIN, MAINTENANCE, GOLF_PRO

It happens when a cart leaves course property boundary.

_**List Of Notifications:**_

_Not implemented on backend_
 
_**Push notification:**_

JSON body of push notification example:
 
Single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Cart Out off course",
       	    "alert" : "Cart Cart #24 is out off course",   
       	    "sound" : "default"
   	},
   	"cartOutOffCoursePayload" : {
            "courseId" : "",
            "cartId" : "",
            "cartName" : "",
            "cartStatus" : ""
        }
}
```

<a name="2.9"></a>
## 2.9 Cart rotation (fiq_cart_rotation)

_**Roles:**_ GOLF_PRO, CUSTOMER_ADMIN

_**Condition:**_
To make decision system uses normal distribution algorithm. If rotation hours value below 20% these carts should be put in rotation (max 4 carts per notification with lowest rotation hours). If above 80% the carts should be taken out of rotation (max 4 carts per notification with highest rotation hours).

_**List Of Notifications:**_

Not implemented on backend
 
_**Push notification:**_

JSON body of push notification example:
 
Single and multiple user:
```javascript
{
        "aps" : {
            "title" : "Cart Rotation",
       	    "alert" : "Cart Rotation for course 101 finished work on",   
       	    "sound" : "default"
        },
        "cartRotationPayload" : {
            "courseId" : "",
            "assetsForRotation" : ""
        }
}
```
 