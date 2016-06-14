
*DRAFT* CESM User's Guide (CESM1.3 Release Series User's Guide)
(`PDF`_)
========


CESM Software Engineering Group (CSEG)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
NCAR




: **Table of Contents**::1. `Introduction`_:
    :`How To Use This Document`_:
        :`CESM Model Version Naming Conventions`_:

    :`CESM Overview`_:
        :`CESM Software/Operating System Prerequisites`_::`CESM
        Components`_::`CESM Component Sets`_::`CESM Grids`_::`CESM
        Machines`_::`CESM Validation`_:

    :`Downloading CESM`_:
        :`Downloading the code and scripts - starting with
        CESM1.2.1`_::`Obtaining new release versions of CESM - prior to
        CESM1.2.1`_::`Downloading input data`_:

    :`Quick Start (CESM Workflow)`_:

:2. `Creating and Setting Up A Case`_:
    :`How to create a new case`_:
        :`New Component Set Naming Convention`_::`New Overall Model Grid
        Naming Convention`_::`Using create_newcase`_:

    :`How to set up a case and customize the PE layout`_:
        :`Calling **cesm_setup**`_::`Changing the PE layout`_:

    :`Multi-instance component functionality`_::`Modifying an xml
    file`_::`Cloning a case (Experts only)`_:

:3. `Building CESM`_:
    :`How do I build my model?`_::`Input data`_:
        :`User-created input data`_::`Using the input data server`_:

    :`Rebuilding the model`_:

:4. `Running CESM`_:
    :`Customizing runtime settings`_:
        :`Controlling starting, stopping and restarting a run`_::`Customizing
        component-specific namelist settings`_::`Controlling output data`_:

    :`Load balancing a case`_:
        :`Model timing data`_::`Using model timing data`_:

    :`How do I run a case?`_:
        :`Setting the time limits`_::`Submitting the run`_::`Restarting a
        run`_::`Data flow during a model run`_:

    :`Testing a case`_:

:5. `Porting and Validating CESM on a new platform`_:
    :`Porting Overview`_::`Step 1: Use create_newcase with a userdefined
    machine name`_::`Step 2: Enabling out-of-the box capability for your
    machine`_::`Step 3: Port Validation`_:

:6. `Use Cases and FAQs`_:
    :`BASICS: A basic example`_::`BASICS: How do I set up a branch or
    hybrid run?`_::`BASICS: What calendars are supported in
    CESM?`_::`BASICS: How do I change processor counts and component
    layouts on processors?`_::`BASICS: What are CESM xml variables and
    CESM environment variables?`_::`BASICS: How do I modify the value of
    CESM xml variables?`_::`BASICS: Why aren't my $CASEROOT xml variable
    changes working?`_::`BASICS: How do I run multiple cases all using a
    single executable?`_::`BASICS: How do I use the ESMF library and ESMF
    interfaces?`_::`BASICS: Why is there file locking and how does it
    work?`_::`BASICS: What are the directories and files in my case
    directory?`_::`IO: What is pio?`_::`IO: How do I use pnetcdf?`_::`CAM:
    How do I customize CAM output fields?`_::`CAM: How do I customize CAM
    forcings?`_::`CAM/CLM: How do I change history file output frequency
    and content for CAM and CLM during a run?`_::`CAM: How do I use B
    compset history output to create SST/ICE data files to drive an F
    compset?`_::`POP/CICE: How are CICE and POP decompositions set and how
    do I override them?`_::`POP: How do I initialize POP2 with a spun-up
    initial condition?`_::`DRIVER: Is there more information about the
    coupler/driver implementation?`_::`DRIVER: How do I pass in new fields
    between components?`_::`EXPERTS: How do I add a new user-defined
    component set?`_::`EXPERTS: How do I add a new user-defined
    grid?`_::`EXPERTS: How do I carry out data assimilation using CAM and
    DART?`_::`EXPERTS: How do I add a new CESM model component?`_:

:7. `CESM Testing`_:
    :`Testing overview`_::`Using **create_production_test**`_::`Using
    **query_tests**`_::`Using **create_test**`_::`Debugging Tests That
    Fail`_:

:8. `Troubleshooting`_:
    :`Troubleshooting create_newcase`_::`Troubleshooting job submission
    problems`_::`Troubleshooting runtime problems`_::`Additional
    Troubleshooting Information`_:

:`Glossary`_:

: **List of Tables**::1-1. `Recommmended Software Package Versions by
Machine`_::2-1. `Result of invoking **create_newcase**`_::2-2. `Result
of calling **cesm_setup**`_:



`Next`_ Introduction
.. _CESM Model Version Naming Conventions: c12.html#modelVersions
.. _Changing the PE layout: x715.html#case_conf_setting_pes
.. _CAM: How do I use B compset history output to create SST/ICE data files to drive an F compset?: x2306.html
.. _Multi-instance component functionality: x836.html
.. _Controlling starting, stopping and restarting a run: c1113.html#run_start_stop
.. _create_newcase: c513.html#AEN600
.. _Glossary: g2927.html
.. _How to set up a case and customize the PE layout: x715.html
.. _EXPERTS: How do I add a new user-defined grid?: x2417.html
.. _Downloading input data: x290.html#download_ccsm_inputdata
.. _CESM Component Sets: x32.html#ccsm_component_sets
.. _New Overall Model Grid Naming Convention: c513.html#grid_names
.. _BASICS: How do I change processor counts and component layouts on processors?: x1927.html
.. _CESM Validation: x32.html#ccsm_validation
.. _BASICS:  What are the directories and files in my case directory?: x2043.html
.. _User-created input data: x1045.html#user_input_data
.. _BASICS: Why is there file locking and how does it work?: x2017.html
.. _cesm_setup: x715.html#AEN717
.. _EXPERTS: How do I add a new CESM model component?: x2610.html
.. _Downloading CESM: x290.html
.. _PDF: ug.pdf
.. _DRIVER: How do I pass in new fields between components?: x2397.html
.. _create_test: x2731.html
.. _BASICS: What calendars are supported in CESM?: x1923.html
.. _Step 3: Port Validation: x1827.html
.. _CESM Overview: x32.html
.. _Step 2: Enabling out-of-the box capability for your machine: x1794.html
.. _Next: c12.html
.. _Input data: x1045.html
.. _create_production_test: x2691.html
.. _EXPERTS: How do I carry out data assimilation using CAM and DART?: x2551.html
.. _cesm_setup: x715.html#AEN761
.. _CAM: How do I customize  CAM output fields?: x2172.html
.. _BASICS: How do I set up a branch or hybrid run?: x1894.html
.. _CESM Grids: x32.html#ccsm_grids
.. _Cloning a case (Experts only): x928.html
.. _Load balancing a case: x1516.html
.. _Additional Troubleshooting Information: x2923.html
.. _Using model timing data: x1516.html#using_timing_info
.. _BASICS: How do I modify the value of CESM xml variables?: x1968.html
.. _Restarting a run: x1582.html#running_ccsm_restarts
.. _Creating and Setting Up A Case: c513.html
.. _Quick Start (CESM Workflow): x382.html
.. _Setting the time limits: x1582.html#running_ccsm_running_timelimit
.. _Recommmended Software Package Versions by Machine: x32.html#required_software_table
.. _BASICS: A basic example: c1868.html#use_case_basic
.. _EXPERTS: How do I add a new user-defined component set?: x2401.html
.. _Testing a case: x1734.html
.. _BASICS: How do I run multiple cases all using a single executable?: x1979.html
.. _Troubleshooting runtime problems: x2897.html
.. _BASICS: Why aren't my $CASEROOT xml variable changes working?: x1974.html
.. _Model timing data: x1516.html#timing_info
.. _CESM Testing: c2676.html
.. _How to create a new case: c513.html#how_to_create_case
.. _Rebuilding the model: x1097.html
.. _Using create_newcase: c513.html#using_create_newcase
.. _Building CESM: c986.html
.. _DRIVER: Is there more information about the coupler/driver implementation?: x2393.html
.. _Controlling output data: c1113.html#running_ccsm_env_output
.. _CESM Machines: x32.html#ccsm_machines
.. _Using the input data server: x1045.html#input_data_server
.. _query_tests: x2698.html
.. _Customizing component-specific namelist settings: c1113.html#customizing_components
.. _Submitting the run: x1582.html#running_ccsm_running_submit
.. _Use Cases and FAQs: c1868.html
.. _Porting Overview: c1738.html#port_overview
.. _Troubleshooting create_newcase: c2882.html#troubleshooting_newcase
.. _BASICS: How do I use the ESMF library and ESMF interfaces?: x1996.html
.. _Testing overview: c2676.html#ccsm_tests_summary
.. _Downloading the code and scripts - starting with CESM1.2.1: x290.html#download_ccsm_code
.. _Modifying an xml file: x886.html
.. _Porting and Validating CESM on a new platform: c1738.html
.. _Obtaining new release versions of CESM - prior to CESM1.2.1: x290.html#obtaining_new_verions
.. _Step 1: Use create_newcase with a userdefined machine name: x1748.html
.. _Data flow during a model run: x1582.html#running_ccsm_data_flow
.. _Debugging Tests That Fail: x2864.html
.. _How do I run a case?: x1582.html
.. _POP: How do I initialize POP2 with a spun-up initial condition?: x2372.html
.. _POP/CICE: How are CICE and POP decompositions set and how do I override them?: x2366.html
.. _How do I build my model?: c986.html#AEN989
.. _Customizing runtime settings: c1113.html#running_ccsm_runtime
.. _Running CESM: c1113.html
.. _IO: How do I use pnetcdf?: x2168.html
.. _IO: What is pio?: x2147.html
.. _New Component Set Naming Convention: c513.html#compset_names
.. _Troubleshooting job submission problems: x2890.html
.. _CESM Software/Operating System Prerequisites: x32.html#software_system_prerequisites
.. _CESM Components: x32.html#ccsm_components
.. _How To Use This Document: c12.html#howtouse
.. _Troubleshooting: c2882.html
.. _CAM: How do I customize CAM forcings?: x2241.html
.. _CAM/CLM: How do I change history file output frequency and content for
CAM and CLM during a run?: x2268.html
.. _BASICS: What are CESM xml variables and CESM environment variables?: x1955.html
