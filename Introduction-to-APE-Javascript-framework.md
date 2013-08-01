**Contents**

+ [Introduction to APE Javascript framework](#introduction-to-ape-javascript-framework)
 + [Introduction](#introduction)
  + [Client](#client)
  + [Core](#core)
 + [General working](#general-working)

## Introduction to APE Javascript framework <a id="introduction-to-ape-javascript-framework"></a>

The APE JavaScript Framework is divided in two distinct part : the "Client" and the "Core".
### Introduction <a id="introduction"></a>
#### Client <a id="client"></a>

The JSF Client is a small javascript script. It's aim is to load the Core and allow your javascript application to interact with Core.

There are two javascript clients for APE JSF:
+ One especially for MooTools (take advantage of MooTools class)
+ One for any other framework 

If you use mootools on your website chose apeClientMoo, otherwise use apeClientJS
#### Core <a id="core"></a>

The JSF Core handle all the interactions with the server : send/receive data, session management, transport method, ... It does all the hard work for you ;-)

APE Core is written using MooTools, as the core is executed inside an iframe the use of mootools doesn't conflict with frameworks you use on your website/application. We focused on providing a small javascript Core ~5KB (gzipped) with mootools bundled in it.
### General working <a id="general-working"></a>

The APE JSF Client creates an iframe, and loads the Core on it. Client and Core communicate with an event system. The Core sends Events depending on received RAWS and sent Commands. It is possible to add a callback function on each event transmitted by the Core.
_(TODO add missing picture)_