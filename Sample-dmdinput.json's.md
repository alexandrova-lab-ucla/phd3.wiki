## Simplist Protein Simulation in πDMD
The following is the simplist dmdinput.json file that can be used with almost any system (though it does not treat protonation states, freeze disulfide bridges, or freeze the metals necessarily). It runs for  roughly 10ns. 

```json
{
    "Thermostat" : "ANDERSON",
    "Initial Temperature" : 0.1,
    "Final Temperature" : 0.1,
    "HEAT_X_C" : 0.1,
    "Echo File" : "echo",
    "Movie File" : "movie",
    "Restart File" : "dmd_restart",
    "dt" : 200,
    "Time" : 200000,

    "titr" : {
        "titr on" : false,
        "dt" : 100,
        "pH" : 7,
        "Buried Cutoff" : 0.75,
        "Partner Distance" : 3.5,
        "Fixed States" : []
    },

    "Freeze Non-Residues": false,
    "Restrict Metal Ligands": true,

    "Custom protonation states" : [
    ],
    "Frozen atoms" : {
        "Chains": [],
        "Residues": [],
        "Atoms" : []
    },
    "Restrict Displacement" : [
    ],
    "Commands": {
    },
    "Remaining Commands": {
    }
}
```
