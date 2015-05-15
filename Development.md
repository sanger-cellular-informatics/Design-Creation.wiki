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
* When developing on LIMS2 or WGE and you need to modify WebAppCommon code you will want to setup some environment variables so your dev app knows to look in your work directories: 
    * the example below points to my folder locations, yours will of course be different

```
export SHARED_WEBAPP_TT_DIR=/nfs/users/nfs_s/sp12/workspace/WebApp-Common/shared_templates
export SHARED_WEBAPP_STATIC_DIR=/nfs/users/nfs_s/sp12/workspace/WebApp-Common/shared_static
export FARM3_BSUB_WRAPPER=/nfs/users/nfs_s/sp12/workspace/LIMS2-Webapp/tmp/run_in_farm3_devel
export LIMS2_REST_CLIENT_CONFIG=/nfs/users/nfs_s/sp12/workspace/LIMS2-HTGT-Migrate/tmp/lims2-sp12-rest-client.conf
export DEFAULT_DESIGNS_DIR=/lustre/scratch110/sanger/sp12/lims2_design_test
export PERL5LIB=/nfs/users/nfs_s/sp12/workspace/WebApp-Common/lib:$PERL5LIB
```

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
