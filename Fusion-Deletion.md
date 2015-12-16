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

### Converting Gibson-Deletion to Fusion-Deletion
#### 3F Conversion
oligo_length is from Gibson oligo, as recombineering oligos need to be 50mers
* Chr_start
`=IF(Strand=1,Start_coordinate, else Start_coordinate-(50-oligo_length))`

* Chr_end
`=IF(Strand=1,End_coordinate+(50-oligo_length), else End_coordinate)`

#### 5F Conversion
* Chr_start
`=IF(Strand=1,Start_coordinate-(50-oligo_length),else Start_coordinate)`

* Chr_end
`=IF(Strand=1,End_coordinate, else End_coordinate+(50-oligo_length))`

#### Oligo Sequence
* 5R to Fusion
`IF Strand = 1, then oligo is fwd (complement), else is rev (reverse_complement)`

* 3F to Fusion
`IF Strand = 1, then oligo is rev (rev_complement), else is fwd (complement)`

### Gibson - Fusion conversion
The conversion is started by LIMS2's Create Design page. The modify_fusion_oligos function in the ConsolidateDesignData module is the only section utilised by LIMS2. Minor changes have been made to allow for the conversion to only complete what is necessary for the conversion. At the current moment there is no way to convert a design from the command line.