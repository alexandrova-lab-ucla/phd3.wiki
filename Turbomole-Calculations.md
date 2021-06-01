## definput.json Options

Geometry specifications are allowed within definput.json and are controlled by the parameters within the `geometry` section of the file.
- `cartesians` (bool): Specifies to use cartesian coordinates
- `idef` (dictionary): For freezing internal coordinates. Contains the following options
    - `idef_on` (bool): Specifies if there are frozen internal coordinates. If true, then it will read the rest of the `idef` section for specifications. Note, `idef` must be used in conjunction with an internal coordinate scheme (`ired` or `iaut`). It cannot be used with cartesian coordinates!
    - `freeze_stretch` (list of strings): Specifies bonds between atoms which should be frozen. Takes a list of strings containing a `atomNum1,atomNum2` where the bonds between atomNum1 and atomNum2 is frozen. For example ```"freeze_stretch": ["4,54", "3,24"]``` will freeze the bond between atom 4 and 54 as well as the bond between 3 and 24.
    - `freeze_dihedral` (list of strings): Specifies dihedral angles to freeze. Takes a list of strings containing a `atomNum1,atomNum2,atomNum3,atomNum4` where the dihedral defined by atomNum, atomNum2, atomNum3, atomNum4 is frozen. For example ```"freeze_dihedral": ["1,2,3,4"]``` will freeze the dihedral defined by atoms 1, 2, 3, 4.
- `ired` (bool): Specifies if automatic internal redundant coordinates should be used.
- `iaut` (dictionary): Used for manual internal coordinate specifications. Contains the following options
    - `iaut_on` (bool): Specifies if manual specification of internal coordinates should be used. If true, it will read the rest of this section.
    - `bonds` (list of strings): Specifies the bonds to include. Takes a list of strings containing a `atomNum1,atomNum2` where a bond is placed between atomNum1 and atomNum2 for the purposes of internal coordinates. For example ```"bonds": ["1,5", "10,8"]``` will place connections between atoms 1 and 5, and 10 and 8.

