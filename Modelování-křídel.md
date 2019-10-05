Pří návrhu rotorových listů jsme otestovali nový způsob modelování křídel. Tento způsob spočívá v tom, že se model nemodeluje tak, že je dutý. Ale reverzně. OpenSCAD (STL) model je tedy plný objekt, který obsahuje tenké štěrbiny v místech výztuh. 

Tisk probíhá tak, že se ve sliceru nastaví nulová výplň a požadovaný počet perimentrů. 

Ukázka modelu je například zde: [blade.scad](https://github.com/ThunderFly-aerospace/TF-G1/blob/519396a6817008a7219189fdc83892139e7f866c/src/testing/blade.scad) a [blade.stl](https://github.com/ThunderFly-aerospace/TF-G1/blob/519396a6817008a7219189fdc83892139e7f866c/STL/testing/blade.stl).

Model tedy vypadá tak, že je to plný airfoil profil a z něho jsou následně odečtené velmi tenké kvádříky. V místech těchto kvádříků pak vznikne plná stěna. 
