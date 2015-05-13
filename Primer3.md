# DesignCreate::Util::Primer3
Wrapper around Primer3, makes use of [Bio::Tools::Primer3Redux](https://metacpan.org/pod/Bio::Tools::Primer3Redux) parse output and [Bio::Tools::Run::Primer3Redux](https://metacpan.org/pod/Bio::Tools::Run::Primer3Redux) run Primer3.

In addition modules parses out the details of the left and right primer explain flags from primer3 log output.
This gives details on how many potential primers there were and the numbers that were excluded.

# Primer3 Options
List of the main Primer3 options we use, along with some brief notes on their usage.

## Sequence Inputs

### SEQUENCE_TEMPLATE (nucleotide sequence; default empty)
* The sequence from which to choose primers. The sequence must be presented 5' -> 3'

### SEQUENCE_TARGET (interval list; default empty)
* If one or more targets is specified then a legal primer pair must flank at least one of them
* We only set one target

### SEQUENCE_EXCLUDED_REGION ( interval list; default empty )
* Primers will not overlap regions specified by this option
* Space seperated list in form `<start>,<length>`

### SEQUENCE_INCLUDED_REGION ( interval list; default empty )
* Region were we must search for primers.
* In form `<start>,<length>`

### There are many other options that can be set:
* overlaps, areas were primers must overlap
* force primers 5' or 3' end to a specific position
* etc, see Primer3 docs

## Global Inputs

### PRIMER_TASK (string; default generic)
* what primers to pick ( e.g pairs, single etc )
* default used: generic - picks primer pairs

### PRIMER_NUM_RETURN (int; default 5)
* Max number of primers to return
* we default to 12
* returned by order, sorted on quality

### PRIMER_PRODUCT_SIZE_RANGE (size range list; default 100-300)
* list of size of the allowed product size
* we currently use 300-3000

### PRIMER_OPT_SIZE (int; default 20)
* optimum primer size
* we use 25

### PRIMER_MAX_SIZE (int; default 27)
* max size of primer ( can not exceed 35 )
* we use 28

### PRIMER_MIN_SIZE (int; default 18)
* minumum size of primer
* we use 22

### PRIMER_MIN_LEFT_THREE_PRIME_DISTANCE (int; default -1)
* When returning multiple primer pairs, the minimum number of base pairs between the 3' ends of any two left primers.
* We have specified a value of 6

### PRIMER_OPT_GC_PERCENT (float; default 50.0)
* optimum gc percentage
* we use 50%

### PRIMER_MAX_GC (float; default 80.0)
* max gc percentage
* we use 60%

### PRIMER_MIN_GC (float; default 20.0)
* minimum gc percentage
* we use 40%

### PRIMER_GC_CLAMP (int; default 0)
* Require the specified number of consecutive Gs and Cs at the 3' end of both the left and right primer.

### PRIMER_MAX_END_GC (int; default 5)
* The maximum number of Gs or Cs allowed in the last five 3' bases of a left or right primer.

### PRIMER_MIN_TM (float; default 57.0)
* Minimum acceptable melting temperature (Celsius) for a primer oligo.

### PRIMER_OPT_TM (float; default 60.0)
* Optimum melting temperature (Celsius) for a primer.

### PRIMER_MAX_TM (float; default 63.0)
* Maximum acceptable melting temperature (Celsius) for a primer oligo.

## Primer Checks
Options for some of the other checks Primer3 carries out on the primers.

### PRIMER_LOWERCASE_MASKING (int; default 0)
* This option allows for intelligent design of primers in sequence in which masked regions (for example repeat-masked regions) are lower-cased
* we set this to 1
* A value of 1 directs primer3 to reject primers overlapping lowercase a base exactly at the 3' end.
* This property relies on the assumption that masked features (e.g. repeats) can partly overlap primer, but they cannot overlap the 3'-end of the primer.
* In other words, lowercase bases at other positions in the primer are accepted, assuming that the masked features do not influence the primer performance if they do not overlap the 3'-end of primer.
