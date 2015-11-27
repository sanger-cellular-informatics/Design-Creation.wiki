Fusion-Deletion designs are similar to Gibson-Deletion designs. 
The key differences are:
* Five prime region spanned to cover the whole region
* Three prime region spans inner region from what was 5R on the Gibson-Deletion to 3F
* 5R and 3F have become U5 and D3
    * These have been extended to 50nt
* 5F and 3R have been shortened to 15nt
    * These will be known as f5F and f3R


### +ve Stranded Design 

```
|--                       five prime region                     --|
              |--        three prime region       --|
                           |exon region| 
 f5F               U5         TARGET          D3               f3R
|===|---------|==========|-|   >>>>    |-|==========|---------|===|
|---|                                                                   > f5F Region Length
    |---------|                                                         > f5F Region Offset
              |----------|                                              > U5 Region Length
                         |-|                                            > U5 Region Offset
                                       |-|                              > D3 Region Offset
                                         |----------|                   > D3 Region Length
                                                    |---------|         > f3R Region Offset
                                                              |---|     > f3R Region Length
```

### -ve Stranded Design

```
|--                       five prime region                     --|
              |--        three prime region       --|
                           |exon region| 
 f3R               D3         TARGET          U5               f5F
|===|---------|==========|-|   >>>>    |-|==========|---------|===|
|---|                                                                   > f3R Region Length
    |---------|                                                         > f3R Region Offset
              |----------|                                              > D3 Region Length
                         |-|                                            > D3 Region Offset
                                       |-|                              > U5 Region Offset
                                         |----------|                   > U5 Region Length
                                                    |---------|         > f5F Region Offset
                                                              |---|     > f5F Region Length
```