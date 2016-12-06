**Keystate Endpoint**  
**Address:** http://<server>/v3/nc/state/key  
**Definition:** [State.js](https://github.com/steptools/NC.js/blob/master/src/server/api/v3/state.js)  
Returns the most up-to-date 'full scene' with all geometry currently shown.  
**Keystate:**  

    {
      'project': string,
      'workingstep': string,
      'time_in_workingstep': 0,
      'geom': geomRef[]
    }

Property|Unit|Description
---|---|---
Project|string|The name of the project this keystate applies to.
workingstep|string|The ID of the [Workingstep](https://github.com/steptools/NC.js/wiki/Workplan-endpoint) this keystate applies to.
time_in_workingstep|N/A|Always 0. Unused property.
geom|[geomRef](https://github.com/steptools/NC.js/wiki/Geometry-References)[]|An array of all the geometry in this scene.