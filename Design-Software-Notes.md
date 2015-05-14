This software is built using [MooseX::App::Cmd](https://metacpan.org/pod/MooseX::App::Cmd).
This module is a combination on [MooseX::Getopt](https://metacpan.org/pod/MooseX::Getopt) and [App::Cmd](https://metacpan.org/pod/App::Cmd), read these docs for more extensive details on how to use these modules.

The basic setup is as follows:
* Use MooseX::App::Cmd to set up 2 classes of command line scripts:
    * Step Commands
    * Complete Commands
* The process of creating a design is made up of multiple steps, each of these steps has their own command, which is part of the DesignCreate::Cmd::Step namespace.
* You can multiple steps in a pre-defined order to create a design, this is a complete command as is part of the DesignCreate::Cmd::Complete namespace.
* So a complete command is basically a joining together of multiple step commands in a specific order.
* Multiple complete commands, corresponsing to different design types, are created by combining steps together.

# Module Breakdown
A brief breakdown of the main modules / namespaces, more detailed notes can be found by reading the pod for each of the files.

## DesignCreate::Cmd
* Base class for all the command modules
* Contains attributes and methods common to all commands.
* Sets up logging for all commands.

## DesignCreate::Cmd::Step
* Namespace for all the 'step' command modules.
* [DesignCreate::Cmd::Step](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step.pm) has common code shared by all class modules.
* Each subclass implements a `execute` subroutine.
* Each subclass consumes a specific role that does the actual work, the role is named after the class and is in the [DesignCreate::CmdRole](https://github.com/htgt/Design-Creation/tree/devel/lib/DesignCreate/CmdRole) namespace.

| DesignCreate::Cmd::Step Class                                                                                                                      | Description                                                               |
|----------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [ConsolidateDesignData](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/ConsolidateDesignData.pm)                     | Bring together all the design data into one YAML file                     |
| [ConsolidateShortenArmDesignData](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/ConsolidateShortenArmDesignData.pm) | Same as above but for shorten arm Designs                                 |
| [FetchOligoRegionsSequence](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/FetchOligoRegionsSequence.pm)             | Fetch sequence for oligo target regions                                   |
| [FilterGibsonOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/FilterGibsonOligos.pm)                           | Filter out invalid oligos for Gibson designs                              |
| [FilterOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/FilterOligos.pm)                                       | Filter out invalid oligos for legacy designs                              |
| [FindGibsonOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/FindGibsonOligos.pm)                               | Get oligos for Gibson designs                                             |
| [FindOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/FindOligos.pm)                                           | Get oligos for legacy designs                                             |
| [OligoPairRegionsGibson](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/OligoPairRegionsGibson.pm)                   | Work out coordinates for oligo pair regions in Gibson designs             |
| [OligoPairRegionsGibsonDel](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/OligoPairRegionsGibsonDel.pm)             | Work out coordinates for oligo pair regions in Gibson deletion designs    |
| [OligoRegionsConditional](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/OligoRegionsConditional.pm)                 | Work out coordinates for oligo pair regions in legacy conditional designs |
| [OligoRegionsGlobalOnly](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/OligoRegionsGlobalOnly.pm)                   | Work out coordinates for global oligo pair regions in legacy designs      |
| [OligoRegionsInsDel](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/OligoRegionsInsDel.pm)                           | Work out coordinates for oligo pair regions in legacy indel designs       |
| [PersistDesign](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/PersistDesign.pm)                                     | Persist design to LIMS2 or WGE database through its REST API              |
| [PickBlockOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/PickBlockOligos.pm)                                 | Pick best U and D block oligo pairs                                       |
| [PickGapOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/PickGapOligos.pm)                                     | Pick best Gap oligo pairs ( G5 & G3 )                                     |
| [RunAOS](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/RunAOS.pm)                                                   | A wrapper around AOS                                                      |
| [TargetCurrentDesign](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/TargetCurrentDesign.pm)                         | Work out target region coordinates of a current LIMS2 design              |
| [TargetExons](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/TargetExons.pm)                                         | Work out target coordinates for a exon(s)                                 |
| [TargetLocation](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Step/TargetLocation.pm)                                   | Work out custom location target region coordinates                        |

## DesignCreate::Cmd::Complete
* Namespace for all the 'complete' command modules.
* Makes use of the [Inner & Augment](https://metacpan.org/pod/Moose::Manual::MethodModifiers#INNER-AND-AUGMENT) method modifiers in Moose.
* [DesignCreate::Cmd::Complete](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete.pm) has common code shared by all class modules.
    * Had code to creating and updating design attempt records in LIMS2 / WGE to track the progress of design creations.
    * The main execute method is in here, it calls `inner` to execute the code in the sub classes execute method ( which uses the `augment` modifier ).
    * The execute method here carries out common tasks such as error catching, logging and design attempt updating.
* Each DesignCreate::Cmd::Complete subclass consumes multiple Roles ( Steps ) that when put together create a complete design.
* Different design types are created by combining combinations of steps.

| DesignCreate::Cmd::Complete Classes                                                                                                              | Description                                                 |
|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| [ConditionalDesignLocation](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/ConditionalDesignLocation.pm)       | Create a Conditional design based on a custom location      |
| [DeletionDesignExon](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/DeletionDesignExon.pm)                     | Create a deletion design targeting specific exon(s)         |
| [DeletionDesignLocation](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/DeletionDesignLocation.pm)             | Create a deletion design targeting a custom location        |
| [GibsonDeletionDesignExon](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/GibsonDeletionDesignExon.pm)         | Create a Gibson deletion design targeting specific exon(s)  |
| [GibsonDeletionDesignLocation](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/GibsonDeletionDesignLocation.pm) | Create a Gibson deletion design targeting a custom location |
| [GibsonDesignExon](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/GibsonDesignExon.pm)                         | Create a Gibson design targeting specific exon(s)           |
| [GibsonDesignLocation](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/GibsonDesignLocation.pm)                 | Create a Gibson design targeting a custom location          |
| [ShortenArmDesign](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Cmd/Complete/ShortenArmDesign.pm)                         | Create a shortened arm design from a current legacy design  |

## DesignCreate::Constants
* Stores constant variables shared amoungst the codebase.

## DesignCreate::Exception
* The modules in this namespace handle throwing expections, subclasses are for specific types of errors

```
    DesignCreate::Exception::MissingFile
    DesignCreate::Exception::NonExistantAttribute
    DesignCreate::Exception::OligoPairRegionValidation
    DesignCreate::Exception::OligoValidation
    DesignCreate::Exception::Primer3FailedFindOligos
    DesignCreate::Exception::Primer3RunFail
```

## DesignCreate::Types
* Custom Moose attribute types used in codebase, e.g:
    * Chromosome
    * Strand
    * Species

## DesignCreate::Utils
* The modules in this namespace store utility methods used by multiple command steps.
* Code used by various modules in the code base.

```
    DesignCreate::Util::Exonerate
    DesignCreate::Util::PickBlockOligoPair
    DesignCreate::Util::Primer3
    DesignCreate::Util::BWA
```

## DesignCreate::Role
* Roles used to share common code amougst the DesignCreate::Cmd::Step namespace.
* All the commands consumes the [DesignCreate::Role::Common](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/Common.pm) role.
* Sharing code here also enables easier testing, the test classes can comsume this role as well.

| Role                                                                                                                         | Description                                                  |
|------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| [Common](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/Common.pm)                                 | Common methods and attributes shared for all command modules |
| [AOS](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/AOS.pm)                                       | Role used to running AOS                                     |
| [EnsEMBL](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/EnsEMBL.pm)                               | Accessor to EnsEMBL API                                      |
| [FilterOligos](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/FilterOligos.pm)                     | Common methods used to filter out bad oligos                 |
| [GapOligoCoordinates](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/GapOligoCoordinates.pm)       | Parameters for Gap oligo coordinates ( G5 and G3 )           |
| [OligoRegionCoordinates](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Role/OligoRegionCoordinates.pm) | Common code for oligo target region finding code             |


* * *

# Testing
* Use Test::Class as framework for tests
* Uses Class::Data::Inheritable to set up class variables
* We can't test against the command modules themselves because they use MooseX::App::Cmd and these modules can only be created from the command line
* To unit test this code we need to create a object and make it consume the DesignCreate::CmdRole role we want to test against
* We use dynamically created Moose::Meta::Class's to test against
    * This is done so we don't need to create multiple boilerplate test classes that only differ by what role they consume
* We create a mock LIMS2::REST::Client object to test the updating of design attempt records.
* Each test class has a `.t` file in the test directory to run it.

## Test::ObjectRole::DesignCreate
* Superclass for all test objects created via `Moose::Meta::Class->create`
* Consumes `DesignCreate::Role::Common`& `DesignCreate::Role::EnsEMBL` roles.
* Has method for dealing with updating design attempts via mock LIMS2 API.

## CmdStep Tests
* [Test::DesignCreate::CmdStep](https://github.com/htgt/Design-Creation/blob/devel/t/lib/Test/DesignCreate/CmdStep.pm) is the base Test::Class object for all tests in this namespace.
    * Has a get_test_object_metaclass method that creates metaclasses for test objects we test against
        * The base class for the test objects is Test::ObjectRole::DesignCreate
        * The test object consumes the role that is currently being tested ( defined by class data: test_role )
        * A metaclass is returned and the new functions can be called on this to create test objects
        * Also can optionally consume extra roles if required
    * Has a get_mock_lims2_api method that returns a mock LIMS2::REST::Client object to test against.
* Tests in this namespace are unit tests, each subroutine should be tested.
* The corresponding command line command is also tested to make sure it can run with no errors.
* The `test_role` class data variable defines which `DesignCreate::CmdRole` we are testing.
* Usually has a corresponding [test_data](https://github.com/htgt/Design-Creation/tree/devel/t/test_data) directory to store data needed to run tests.

## DesignCreate::Role Tests
* Tests for the `DesignCreate::Role` roles are also tested through a similar framework as above.

## CmdComplete Tests
* [Test::DesignCreate::CmdComplete](https://github.com/htgt/Design-Creation/blob/devel/t/lib/Test/DesignCreate/CmdComplete.pm) is the base class for all tests in this namespace.
* These tests just execute the command line command, making use it can run with no errors.

## Util Testing
* Util testing is done outsite the above framework.
* Still uses `Test::Class` but each test constructs its own test object to test against.

# Command Roles

## Pro's
* Ability to unit test modules in the MooseX::App::Cmd framework.
* Can provide commands that invoke multiple cmd-roles

## Con's
* Attribute name clashes
* Method name clashes
* Role can not require a method / attribute that is provided by another role
