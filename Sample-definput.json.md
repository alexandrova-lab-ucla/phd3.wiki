## Organic Geometry Optimization in Water
The following is a standard definput.json that can be used with closed systems (no unpaired electrons) and the specifies the calculation to be done in water and perform a geometry optimization. It uses internal redundant coordinates (ired) for a faster calculation. The b3-lyp function is generally good for organic systems, and any functional can be used realistically. Same goes for the basis set.
```json
{
    "geometry": {
        "cartesians": false,
        "idef": {
            "idef_on": false,
            "freeze_stretch": []
        },
        "ired": true,
        "iaut": {
            "iaut_on": false,
            "bonds": []
        }
    },
    "basis": {
        "all": "def2-SVP"
    },
    "charge": -1,
    "open_shell": {
        "open_shell_on": false,
        "unpaired": 1
    },
    "dft": {
        "dft_on": true,
        "func": "b3-lyp",
        "grid": "m4"
    },
    "rij": true,
    "marij": true,
    "dsp": true,
    "stp": {
        "itvc": 0,
        "trad": 0.1
    },
    "scf": {
        "iter": 3000,
        "conv": 6
    },
    "cosmo": 80,
    "freeze_atoms": [],
    "calculation": "forceopt",
    "geo_iterations": 200,
    "weight": true,
    "gcart": null,
    "denconv": null
}
``` 