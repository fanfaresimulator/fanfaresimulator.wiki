## Network libraries : 
Name       | Comments     | Support       | link
-----------|--------------|---------------|-----------------------------------------------------------------------
Boost.Asio | Seems Good   | Linux/Mac/Win | [[link\|http://www.boost.org/doc/libs/1_65_1/doc/html/boost_asio.html]]
Asio       | Ok           | Linux/Mac/Win | [[link\|http://think-async.com/Asio/]]
ACE        | +Complex     | ???           | [[link\|http://www.cs.wustl.edu/~schmidt/ACE.html]]
C++ Network| Not seen     | ???           | [[link\|http://cpp-netlib.org/index.html]]
QtNetwork  | The one we use| Linux/mac/Win | [[link\|http://doc.qt.io/qt-5/qtnetwork-index.html]] 

Using Qt5 server

## Architecture
TODO

## The Protocol ##

Data is written in Json.

Protocol signilisation is :

```c
typedef enum {                  // sent by, why
  SIG_HELLO,                    // client, identifying himself to the server
  SIG_NOTE,                     // client, sending a note
  SIG_CHOICE_LOBBY,             // client, his lobby choice (NOT YET IMPLEMENTED)
  SIG_CHOICE_PUPITRE,           // client, choice of a pupitre that he wants to play
  SIG_READY,                    // client, ready to start the game
  SIG_START,                    // server, start the game
  SIG_LOBBIES,                  // server, advertise all lobbies (NOT YET IMPLEMENTED)
  SIG_PUPITRES,                 // server, advertise all pupitres
  SIG_PARTITION,                // server, send partition
  SIG_PING                      // both, ping / pong
} Protocol_sig;
```

### General Idea, *"the object"* ###
```js
{
  "type":<Protocol_sig>,
  "data": <Json Value> // depending on Protocol_sig
}
```

### Protocol_sig -> data ###
```
type = HELLO
data = <string> (username)

type = NOTE
data = {Note}

type = CHOICE_LOBBY
data = {Lobby}

type = CHOICE_PUPITRE
data = {Pupitre}

type = READY
no data

type = LOBBIES
data = [Lobby]

type = PUPITRES
data = [Pupitre]

type = PARTITION
data = {
  "notes" :  [Note]
  "pupitres" : [Pupitre]
}
```

### Types ###
Json Note
```js
{
  "timestamp": <double>,
  "signal": <true,false>,
  "pupitre" : {Pupitre},
  "key":<int> [0-127],
  "velocity":<int> [0-127],
  "track":<int>
}
```

JsonPupitre
```js
{
  "track" : <int>,
  "instrument" : {Intrument},
  "taken" : <bool> // (optional : if not present no error and = false when parsed)
}
```

JsonInstrument
```js
{
  "id" : <int>
}
```

JsonPartition
```js
{
  "notes" : [Note],
  "pupitres" : [Pupitre] // maybe useless
}
```


