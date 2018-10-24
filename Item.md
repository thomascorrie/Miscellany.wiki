Code: [Item.cs](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/ContainerPacking/Entities/Item.cs)

An Item represents the entity to be packed into a Container

## Create

Item.Item |
--- |
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Item.Large.png) |

>*Create a new Item*  
> 
>Inputs:  
>>id - *int*  
>>dim1 - *double*  
>>dim2 - *double*    
>>dim3 - *double*    
>>quantity - *int*    
>
>Outputs:  
>>item - *Miscellany Item object*

## Query

Item.CoordX | Item.CoordY | Item.CoordZ
--- | --- | ---
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.CoordX.Large.png) | ![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.CoordY.Large.png) | ![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.CoordZ.Large.png) 

>*Gets the x, y, z coordinates of the location of the packed item within the container*

Item.Dim1 | Item.Dim2 | Item.Dim3
--- | --- | ---
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Dim1.Large.png) | ![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Dim2.Large.png) | ![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Dim3.Large.png) 
 
>*Gets the length of one of the item dimensions*

Item.ID |
--- |
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.ID.Large.png) |

>*Gets the item ID*

Item.IsPacked |
--- |
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.IsPacked.Large.png) |

>*Indicates whether this item has already been packed*

Item.PackDimX | Item.PackDimY | Item.PackDimZ
--- | --- | ---
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.PackDimZ.Large.png)  | ![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.PackDimZ.Large.png)  | ![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.PackDimZ.Large.png) 

>*Gets the x, y, z dimensions of the orientation of the item as it has been packed*

Item.Quantity |
--- |
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Quantity.Large.png) |

>*Gets the item quantity*

Item.Sequence |
--- |
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Sequence.Large.png) |

>*Gets the pack sequence number*

Item.Volume |
--- |
![Item](https://github.com/thomascorrie/Miscellany/blob/master/Miscellany/Resources/Images/Large/Miscellany.ContainerPacking.Entities.Item.Volume.Large.png) |

>*Gets the item volume*
