# HLTV Scorebot Protocol

## Description

## Socket.IO

The Scorebot uses [Socket.IO](http://socket.io/) to connect to it's clients. It sends data in [JSON-Format](http://json.org/).

## Calls

### readyForMatch [matchid]

The Scorebot needs the matchid to provide the data.
You have to emit it with the name readyForMatch.

```javascript
socket.emit('readyForMatch', [matchid])
```

## Events

### Register Event Listener
To get the data you have to register events. If the Scorebot emits a event with the name ```[eventName]``` the ```[callbackFunction]``` gets triggered. The ```[callbackFunction]``` has 1 argument with data in it. (See in the list below.)

```javascript
socket.on([eventName], [callbackFunction]);
```

### Event: log

**!!! BE AWARE LOG PROVIDES ITS DATA AS STRING NOT OBJECT! YOU HAVE TO PARSE IT !!!**

```javascript
socket.on('log', function() {
  arguments[0] = JSON.parse(arguments[0]);
});
```

#### Kill
```json
{
	"log":[
		{
			"Kill": {
				"eventCount":67996067,
				"killerId":35,
				"killerSteamId":"1:0:87428856",
				"killerName":"S0tF1k CSGOHyper.com",
				"killerSide":"TERRORIST",
				"victimId":38,
				"victimSteamId":"1:0:45342612",
				"victimName":"aizy [ild]",
				"victimSide":"COUNTER_TERRORIST",
				"weapon":"ak47",
				"headShot":true
			}
		}
	]
}

{
	"log":[
		{
			"Assist":{
				"eventCount":67996137,
				"assisterId":65,
				"assisterName":"krecker CSGOHyper.com",
				"assisterSide":"TERRORIST",
				"victimId":36,
				"victimName":"KJB",
				"victimSide":"COUNTER_TERRORIST"
			}
		},{
			"Kill":{
				"eventCount":67996136,
				"killerId":39,
				"killerSteamId":"1:1:25859383",
				"killerName":"Dima CSGOHyper.com",
				"killerSide":"TERRORIST",
				"victimId":36,
				"victimSteamId":"1:0:29807412",
				"victimName":"KJB",
				"victimSide":"COUNTER_TERRORIST",
				"weapon":"ak47",
				"headShot":false
			}
		}
	]
}
```


#### Bomb
```json
{
	"log":[
		{
			"BombPlanted":{
				"player":"Dima CSGOHyper.com",
				"eventCount":67996143
			}
		}
	]
}

{
	"log":[
		{
			"RoundEnd":{
				"eventCount":67999442,
				"counterTerroristScore":7,
				"terroristScore":5,
				"winner":"COUNTER_TERRORIST"
			}
		},{
			"BombDefused":{
				"eventCount":67999441,
				"player":"krecker CSGOHyper.com"
			}
		}
	]
}
```


#### Round
```json
{
	"log":[
		{
			"RoundStart":{
				"eventCount":67996105
			}
		}
	]
}

{
	"log":[
		{
			"RoundEnd":{
				"eventCount":67996101,
				"counterTerroristScore":4,
				"terroristScore":8,
				"winner":"TERRORIST"
			}
		}
	]
}
```


#### Player
```json
{
	"log":[
		{
			"PlayerJoin":{
				"eventCount":68001657,
				"player":"KJB"
			}
		},{
			"PlayerJoin":{
				"eventCount":68001656,
				"player":"1uke CSGOHyper.com"
			}
		}
	]
}

{
	"log":[
		{
			"PlayerQuit":{
				"eventCount":68001682,
				"playerName":"Joe",
				"playerSide":"COUNTER_TERRORIST"
			}
		}
	]
}
```


#### Map
```json
{
	"log":[
		{
			"MapChange":{
				"eventCount":68001627,
				"mapName":"de_cache"
			}
		}
	]
}
```


#### Server
```json
{
	"log":[
		{
			"Restart":{
				"eventCount":68002324
			}
		}
	]
}
```


### Event: scoreboard
**This Event provides an Object**
```json
{
	"TERRORIST":[
		{
			"name":"S0tF1k CSGOHyper.com",
			"score":7,
			"deaths":6,
			"alive":true
		},{
			"name":"COLDYY1 CSGOHyper.com",
			"score":6,
			"deaths":6,
			"alive":true
		},{
			"name":"1uke CSGOHyper.com",
			"score":10,
			"deaths":5,
			"alive":true
		},{
			"name":"krecker CSGOHyper.com",
			"score":7,
			"deaths":7,
			"alive":true
		},{
			"name":"Dima CSGOHyper.com",
			"score":10,
			"deaths":8,
			"alive":true
		}
	],
	"CT":[
		{
			"name":"aizy [ild]",
			"score":8,
			"deaths":10,
			"alive":false
		},{
			"name":"MSL'8",
			"score":2,
			"deaths":9,
			"alive":true
		},{
			"name":"Nico [is]",
			"score":8,
			"deaths":6,
			"alive":true
		},{
			"name":"Pip",
			"score":4,
			"deaths":9,
			"alive":true
		},{
			"name":"KJB",
			"score":10,
			"deaths":6,
			"alive":true
		}
	]
}
```



### Event: score
**This Event provides an Object**
```json
{
	"ctScore":"4",
	"tScore":"8"
}
```

## Implementations

- [[Node] HLTV-Scorebot](https://github.com/Nols1000/hltv-scorebot)
- [Browser] HLTV-Scorebot (coming soon)

