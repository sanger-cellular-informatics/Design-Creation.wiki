Special type of design which takes a legacy conditional / deletion type design and attempts to redesign it with shortened 5 arm and 3 arm regions.

This will mean the new design is a merger of the U and D oligos from a existing design with
new G oligos that shorten the arm lengths.

# Design Steps
The steps for this type of design have some variations that are worth noting

## Target
* [DesignCreate::CmdRole::TargetCurrentDesign](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/CmdRole/TargetCurrentDesign.pm).
* The target is actually a current lims2 design id.
* The target region is based around the  U5 and D3 oligo coordinates.

## Oligo Regions
* [DesignCreate::CmdRole::OligoRegionsGlobalOnly](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/CmdRole/OligoRegionsGlobalOnly.pm)
* Only need oligo regions for G5 and G3 oligos.
* Default parameters:
    * region_length_G5: 400
    * region_offset_G5: 800
    * region_length_G3: 400
    * region_offset_G3: 800

## Consolidate Design
* [DesignCreate::CmdRole::ConsolidateShortenArmDesignData](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/CmdRole/ConsolidateShortenArmDesignData.pm)
* Get the U / D oligos from the original design and merging them with the new G oligos that produce shorter arms.

# Usage
* Need access to the LIMS2 REST client to fetch the original design data
    export LIMS2_REST_CLIENT_CONFIG=/nfs/team87/farm3_lims2_vms/conf/lims2-live-rest-client.conf
* Use the `shorten-arm-design` command and specify the old design id with `--design-id`:
    design-create shorten-arm-design --debug --dir foo --target-gene Alg13 --design-id 46913
* Other than that same as other design creations [[Design-Create-Running-Instructions]]
