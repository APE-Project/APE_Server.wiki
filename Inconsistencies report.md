# APE Server

## join - left
Shouldn't this be join - leave


# APE Client
##  Method: join - left
Shouldn't this be join - leave

## Event: userLeft vs userJoin 
Should't this be either:

userLeave - userJoin or
userLeft - userJoined

# General

use of del vs rm vs remove vs delete

Wouldn't it be more consistant to name things either:

del or
remove or
rm or
delete

examples:
rmChan (Server) vs delProperty (Server) vs removeEvent (Client)  PipeDelete (Client event)

use of new vs add vs mk vs create

Wouldn't it be more consistant to name things either:

new or
add or
mk or
create

examples:
newPipe (Client) addUser (Client) mkChan (Server)  multiPipeCreate (Client event)

# Abbreviations

Sometimes abbeviations are used, sometimes not:

rmChan vs removeEvent
mkChan vs addEvent
rmChan () vs getChannelByName