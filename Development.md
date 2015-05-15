Notes of development process of this software.

# Main Design Software
See [[Design-Software-Notes]] for more details.

# Deploying Software
* Software is built using our standard procedures.
* Code must be deployed to 2 places:
* Usual deployment to t87 vms.
* Also deployed to farm3 accessible environment:
    * Done because the t87 vms can not be accessed from farm3
    * We need to run design creation jobs on the farm
* Deployment example, for v0.036 of the code.

```
ssh htgt2
cd /nfs/team87/farm3_lims2_vms/software
wget https://github.com/htgt/Design-Creation/archive/v0.036.tar.gz
cpanm -n --prompt --local-lib perl v0.036.tar.gz
```

# GUI Interface Development
* The code for much of the interface is shared between WGE and LIMS2 via the [WebApp-Common](https://github.com/htgt/WebApp-Common).
    * [WebAppCommon::Design::CreateInterface](https://github.com/htgt/WebApp-Common/blob/devel/lib/WebAppCommon/Design/CreateInterface.pm)
    * Shared template toolkit files: [shared_templates](https://github.com/htgt/WebApp-Common/tree/devel/shared_templates)
    * Shared javascript files: [js](https://github.com/htgt/WebApp-Common/tree/devel/shared_static/js)
* Both interfaces are mostly identical.

## Farm Job Submisson
* Both website submit the design creation jobs to our farm.
* Farm job submission is handled via [WebAppCommon::Util::FarmJobRunner](https://github.com/htgt/WebApp-Common/blob/devel/lib/WebAppCommon/Util/FarmJobRunner.pm).
* This is the reason we need to deploy the Design-Creation code to the `farm3_lims2_vms` folder.
* Additional modules that are needed are also deployed here including:
    * [WebApp-Common](https://github.com/htgt/WebApp-Common).
    * [LIMS2::Utils](https://github.com/htgt/LIMS2-Utils)
    * [LIMS2::Exception](https://github.com/htgt/LIMS2-Exception)
    * Various CPAN modules
* By default work directories for these jobs are stored in:
    * WGE: `/lustre/scratch109/sanger/team87/wge_designs`
    * LIMS2: `/lustre/scratch109/sanger/team87/lims2_designs`
