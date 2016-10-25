Initial connect:  

1. Server sends client to browser. Client establishes websocket connection to be notified on updates.
2. Client requests /v3/nc/state/key (see [Pseudo-Schema](State-&-Geometry-info-pseudo-schema))  [Code in data_loader.js](https://github.com/steptools/NC.js/blob/master/src/client/models/data_loader.js#L361)
3. Client parses keystate [see Client ApplyDelta logic](Client-ApplyDelta-logic) / [Code in data_loader.js](https://github.com/steptools/NC.js/blob/mtconnectstepnode2.0.0/src/client/models/data_loader.js#L365)

On change (tool movement):

1. Server sends {'nc:delta',...} object over websocket. [Code in state.js](https://github.com/steptools/NC.js/blob/NewDeltas/src/server/api/v3/state.js#L73)
2. Client parses state [see Client ApplyDelta logic](Client-ApplyDelta-logic) / [Code in cad_manager.js](https://github.com/steptools/NC.js/blob/master/src/client/models/cad_manager.js#L151)