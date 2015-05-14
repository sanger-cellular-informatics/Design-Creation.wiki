## Code Improvement Ideas

### Need Config files for certain parameters:
* Need some sort of profile for different design types
* Oligo Target Region Definitions mainly
* Can use MooseX::SimpleConfig but:
    * only really use it with one log file
    * seems to suppress the --help option

### Cut down complexity of the OligoCoordinate roles
* too many roles at the moment

## Testing

### Role::AOS
* Factor the tests out for this role into seperate test class

* * *

## Future Functionality

### Phase Finding Code
* Add code to find phase for given design
    * not all designs will have a phase, like the enhancer region designs
* What information do I need to work out phase:
    * Transcript
    * Target Exon

### Automatically re-run oligo finding
* We may not find a good pair oligos so need to use new parameters.
* Tweak oligo region coordiantes automatically?
* Can call expand on a slice, maybe use this feature?

## Modify Existing Design
* There are cases where one set of oligos for a design work ( say the 5 arm ) and the other set ( 3 arm ) do not.
* Mark would like to be able to just redesign the 3 arm oligos in this case, so we create a new design with new 3 arm oligos but the same 5 arm oligos.
* Should be possible to modify the design create commands to do this, we do something similar for the short arm designs.
* Would be nice to make this generic enough ( for gibson designs at least ) so we can stick any pair of oligos and only attempt to find the remaining pairs of oligos.

### Design Coordinate Pre-Check
* Additional check on coordinates to make sure they are sane
* Talk to Mark about what these checks may be.

