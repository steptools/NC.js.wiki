On receipt of a [Key/Delta]State, the client invokes the [applyDelta function in nc.js](https://github.com/steptools/NC.js/blob/master/src/client/models/nc.js#L221)

1. Hide any geometry currently displayed
2. Call the [dynamicShell handler](https://github.com/steptools/NC.js/blob/NewDeltas/src/client/models/nc.js#L265), which attempts to update the dynamic shell if necessary (if newversion > currentversion). [
3. Display any requested geometry which is in our local cache
4. Queue geometry loads from server for geometry which is not in local cache