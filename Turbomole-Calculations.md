## definput.json Options

Geometry specifications are allowed within definput.json and are controlled by the parameters within the `geometry` section of the file.
- `cartesians` (bool): Specifies to use cartesian coordinates
- `idef` (dictionary): Contains the following options
    - `idef_on` (bool): Specifies if there are frozen internal coordinates. If true, then it will read the rest of the `idef` section for specifications. Note, `idef` must be used in conjunction with an internal coordinate scheme (`ired` or `iaut`). It cannot be used with cartesian coordinates!
    - `freeze_stretch` (list of strings): Specifies bonds between atoms which should be frozen. For example ```"freeze_stretch": ["4,54", "3,24"]``` will freeze the bond between atom 4 and 54 as well as the bond between 3 and 24.