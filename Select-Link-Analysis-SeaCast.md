## Select Link Analysis in SeaCast

The instructions here are to perform select link analysis for highway assignment for a single time period. These need to be carried out
for each of the time period that you would like to perform select link analysis for. It is important to note that
the select link analysis can be carried out for periods for which assignment results are available. Here's a checklist
before proceeding with select link analysis:

1. SeaCast model has been successfully completed and assignment results are avaialable in each of the 12 emme banks.
2. *select_link_specs.ems* file is available. This specification file is used to run select link analysis.
3. *i* and *j* nodes of the link that should be used for select link analysis.

The steps outlined below are for **7to8** time period emme bank can can be repeated for other time banks.

#### Open model in Emme

Open Emme and load the project "projects/LoadTripTable.emp". Choose the bank "7to8" when prompted. This will load
the "7to8" bank as active bank.

#### Create a select link flag

This step is to create a flag that will be used to identify the link.

1. Click on the "Modeller". This will open the "Modeller" session.
2. From Emme Standard Toolbox select *Data Management > Extra Attribute > Create extra attribute*. This will
open the tool to create extra attribute.
3. Select "link" from the drop down menu in *Attribute type*.
4. Enter "@slink" in the *Name:* field.
5. Enter "Select link flag" in the *Description:* field.
6. Click on *Run*.

This will create a new link attribute called "@slink". The next step is to populate
this attribute with a value of 1 for the link that we want to choose. In the same
Modeller session carry out the following steps:

1. From Emme Standard Toolbox select *Network Calculations > Network calculator*. This will
open the tool to do network calculations.
2. Type numeric **1** in the *Expression* field.
3. Type/Select "@slink" in the *Result attribute:* field.
4. Type the link you want to choose in the *Link Selector:* field. Here's the format 
that can be used for selection:
`link=93150,99372 or link=99372,93150`
This is to ensure that both foward and reverse links are select.
5. Click *Run*. This will populate the attributes for selected link with a value of 1.
Please verify this from summary table that the total number of values changed should be a maximum of 2.

#### Create link attributes to store select link results

The steps outlined in this section will be used to create link level attributes
that will be used to store select link results. As there are 14 highway vehicle
classes that are assigned, we will need to create 14 additional attributes. A generic template
to create new link attributes is as follows:

1. Click on the "Modeller". This will open the "Modeller" session.
2. From Emme Standard Toolbox select *Data Management > Extra Attribute > Create extra attribute*. This will
open the tool to create extra attribute.
3. Select "link" from the drop down menu in *Attribute type*.

For each of the 14 vehicle classes the following naming convention should be used:

| Assigned Attribute Name | Select Link Attribute Name |
|--------------------|----------------------------|
| @sov_inc1          | @slsovinc1                 |
| @sov_inc2          | @slsovinc2                 |
| @sov_inc3          | @slsovinc3                 |
| @hov2_inc1         | @slhov2inc1                |
| @hov2_inc2         | @slhov2inc2                |
| @hov2_inc3         | @slhov2inc3                |
| @hov3_inc1         | @slhov3inc1                |
| @hov3_inc2         | @slhov3inc2                |
| @hov3_inc3         | @slhov3inc3                |
| @tnc_inc1          | @sltncinc1                 |
| @tnc_inc2          | @sltncinc2                 |
| @tnc_inc3          | @sltncinc3                 |
| @medium_truck      | @slmedtrk                  |
| @heavy_truck       | @slhvytrk                  |

#### Run select link analysis

Listed are the steps to run select link analysis in Emme in a Modeller session.

1. From Emme Standard Toolbox select *Traffic Assignment > Path-based traffic analysis*. This will
open the tool to do select link analysis.
2. Click on the folder button. This will open a window to select specfication file.
3. Navigate and choose *select_link_specs.ems" file, click *Open*. This will load the
select link specifications.
4. Click *Run*. This will run the select link analysis for highways assignments for active database which will be 7to8
in this example.
5. Once finished successfully the newly created attributes will be populated with assigned flows
that uses the selected link.

*Note:* The truck assignment results are in passenger car equivalent or auto equivalent
and need to be converted using a factor of 1.5 for medium trucks and 2.0 for heavy trucks
to get actual vehicle counts.
