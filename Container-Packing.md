Miscellany incorporates an implementation of the C# library [3DContainerPacking](https://github.com/davidmchapman/3DContainerPacking) to use the [EB-AFIT container packing algorithm](https://github.com/wknechtel/3d-bin-pack) in Dynamo.

The library is divided into two sections: Entities and PackingService. Entities consists of nodes for creating [Items](https://github.com/thomascorrie/Miscellany/wiki/Item) (the entities to be packed) and [Containers](https://github.com/thomascorrie/Miscellany/wiki/Container) (the entities to pack inside). PackingService consists of algorithms for carrying out the packing.

Sample File: [Miscellany-Samples-PackContainer.dyn](https://github.com/thomascorrie/Miscellany/blob/master/Samples/Miscellany-Samples-PackContainer.dyn)  