## Table of Contents
[[Screencasts|Help#screencasts]]

[[How do I start using the tool?|Help#how-do-i-start-using-the-tool]]

[[Experiments and tracks|Help#experiments-and-tracks]]
* [[What happens when I create an experiment and tracks?|Help#what-happens-when-i-create-an-experiment-and-tracks]]
* [[How do I start an experiment?|Help#how-do-i-edit-an-experiment]]
* [[How do I delete an experiment?|Help#how-do-i-delete-an-experiment]]
* [[How do I copy an experiment?|Help#how-do-i-copy-an-experiment]]
* [[How do I know which learners were sorted into each track?|Help#how-do-i-know-which-learners-were-sorted-into-each-track]]
* [[How do I know when learners visited intervention points?|Help#how-do-i-know-when-learners-visited-intervention-points]]

[[Intervention Points|Help#intervention-points]]
* [[What happens when I create an experiment?|Help#what-happens-when-i-create-an-intervention-point]]
* [[How do I edit an intervention point?|Help#how-do-i-edit-an-intervention-point]]
* [[How do I delete an intervention point?|Help#how-do-i-delete-an-intervention-point]]
* [[How do I add an intervention point to a module?|Help#how-do-i-add-an-intervention-point-to-a-module]]

___________________

## Screencasts
* [Student experience](http://www.screencast.com/t/p4TZMabCyh)
* [Start using the tool](http://www.screencast.com/t/KykOpR1sk)
* [Create and edit an experiment](http://www.screencast.com/t/toqL9TYb)
* [Start an experiment that sorts students by spreadsheet upload](http://www.screencast.com/t/UWlDT9nmgCW)
* [Delete an experiment](http://www.screencast.com/t/8G52S24n4)
* [Copy an experiment](http://www.screencast.com/t/Tt6UvoNwS)
* [Create, edit, and delete an intervention point](http://www.screencast.com/t/FlqdgcRyPaZf)
* [Add an intervention point to a module](http://www.screencast.com/t/3ygM5O5cJ7ns)
* [Download data](http://www.screencast.com/t/LdgjvsKDSR)

## How do I start using the tool?
After the tool has been installed, admins and instructors can visit it in a Canvas course by clicking on the A/B Testing Tool item in the course navigation. If this is the first time you are visiting the tool in this course, you may need to click "Log in" to grant Canvas permission to give the tool the data it needs to function.

## Experiments and Tracks
Experiments contain all of the functionality necessary for an A/B test: creating tracks, sorting learners, specifying the content that they can view, and providing data about their use of the tool in the experiment. Tracks and intervention points are specific to experiments.

### What happens when I create an experiment and tracks?
To create an experiment, go to the dashboard and click New Experiment. That will take you to page where you can name the experiment, add notes, and determine the structure of the experiment. The structure of an experiment includes the experiment's tracks and the method by which learners are sorted into those tracks. This is where you will be able to create and delete tracks, as well as editing the names of each track. 

In addition, this is also where you can choose to have learners sorted by a spreadsheet upload or randomly. If learners are sorted by a spreadsheet upload, the upload process will occur as part of starting the experiment. If learners are sorted randomly, you can specify the probability that a learner will be sorted into each track (weighted random) or choose to use equal weightings (uniform random). Please note that these are the probabilities that a learner has to be sorted into each track, which means that the proportional distribution of learners across tracks may differ.

### How do I edit an experiment?
To edit an experiment, go to the dashboard and click on the pencil icon to the left of the experiment name. This will take you to a page that looks like the create experiment page. If the experiment has not started yet, you can edit the experiment name, add or edit notes, and edit the structure of the experiment. If the experiment has started, you are no longer be able to edit the structure of the experiment (including the sorting  method and number of tracks), though you can still edit the experiment name, experiment notes, and track names.

### How do I start an experiment?

Learners can only access intervention points from experiments that have been started. Experiments can only be started if all intervention point URLs are filled out. Starting an experiment cannot be undone. Once started, the experiment assignment method and number of tracks cannot be changed, although the experiment name and notes can be changed. 

Learners can be sorted randomly or by uploading a spreadsheet. If the learners are being sorted randomly, they will be assigned to tracks when they first visit an intervention point in the experiment. If the learners are being sorted by a spreadsheet upload, the upload will occur as part of the process of starting an experiment.

To start an experiment, click Start Experiment from the dashboard. If the learners are being sorted by a spreadsheet upload, a window will appear with information about how to upload the spreadsheet. It also includes a template file with all of the learners that have not been sorted into a track. You can download this file, select the tracks learners need to be added to, and upload the saved file. If there is an error with the spreadsheet upload, none of the learners will be assigned to tracks. Use the back button on your keyboard to 

### How do I delete an experiment?
To delete an experiment, go to the dashboard and click on the trash icon to the right of the experiment. 

### How do I copy an experiment?
Only experiments with intervention points can be copied. Copying an experiment creates a copy of the experiment with the same structure and intervention points, including intervention point URLs. Regardless of the state of the original experiment, the copied experiment will not have been started, none of the students will have been assigned to tracks, and none of the intervention points will have been installed.

To copy an experiment, go to the dashboard and click Copy Experiment.

### How do I know which learners were sorted into each track?
Learners are sorted into tracks on an experiment-by-experiment basis. To download a list of learners in each track for a particular experiment, go to the dashboard and click Download Students. This is available in a .csv format.

### How do I know when learners visited intervention points? 
The A/B Tool collects data for each learner for each time that learner visits an intervention point. To download this person-period data set for an experiment, go to the dashboard and click Download Interactions. This is available in a .csv format.


## Intervention Points

### What happens when I create an intervention point?
Intervention points must be created within experiments. To create an intervention point, go to the dashboard and click Add Intervention Point for the appropriate experiment. That will take you to a page where you can name the intervention point, manage the intervention point URLs for each track, and make notes. All intervention point URLs must be filled out. Filling out an intervention point URL allows you to preview the page in a new tab to verify the URL.

At an intervention point, each track is sent to its specific intervention point URL. This intervention point URL can open a Canvas page, an external URL displayed in Canvas, or in a new tab. If an intervention point URL opens a Canvas page, learners will be automatically redirected to the Canvas page while still keeping the module navigation. This is best for displaying content that is already in Canvas. If an intervention point URL opens an external URL displayed in Canvas, learners will view the content embedded within Canvas. This is best for content that is outside of Canvas. Certain browsers, such as Chrome and Firefox, will also require that embedded content is secure if your Canvas page is secure (i.e. https) and that embedded content is insecure (i.e. http) if your Canvas page is insecure. If an intervention point URL opens in a new tab, learners will see a button that asks them to open the page in a new tab. This is best for mixed content (i.e. https content embedded in an http page or vice versa) or for cases where content is in a web page that cannot be embedded.

### How do I edit an intervention point?
Intervention points can always be edited. To edit an intervention point, go to the dashboard and click on the intervention point. That will take you to a page where you can name the intervention point, manage the intervention point URLs for each track, and make notes. All intervention point URLs must be filled out. 

If the experiment structure has changed and new tracks have been added, you will need to edit all existing intervention points for that experiment before it can be started.

### How do I delete an intervention point?
Intervention points can be deleted if they are not installed in a module until an experiment starts. After an experiment has started, intervention points cannot be deleted. However, intervention points that are not installed in a course cannot be visited by learners, so if an experiment has started but you do not want learners to access an intervention point, simply [remove the intervention point from the module](http://guides.instructure.com/m/4152/l/41429-how-do-i-remove-module-items).

To delete an intervention point, go to the dashboard and click on the trash icon to the left of the intervention point.

### How do I add an intervention point to a module?
Intervention points must be installed in a course before they can be accessed by students. Intervention points can be added as regular module items to Canvas modules. Module items can have different names than their intervention points. This allows learners to view a module item name that can be different from the intervention point's name.

To [add an item to a module](http://guides.instructure.com/m/4152/l/40386-how-do-i-link-to-an-un-configured-external-tool-in-modules), open modules, add a module item, select the External Tool item type, and set the A/B Tool as the External Tool. The tool may have been configured with a different name in your course.

Click on the A/B Tool, which will take you to a page to Link Resource from External Tool. Select the intervention point from the list of uninstalled intervention points and click Add From List. This will return you to the Add Item in module page, where you can click Add Item to add the intervention point as an item to the module. 
Please do not add any extra configuration for the external tool. In particular, please do not change the URL or "Load in a new tab" options.

After the intervention point has been added to a module, the module and module item need to be published in order for learners to view the intervention point. Any intervention point URLs that are Canvas pages must also be published. In addition, learners can only access intervention points from experiments that have been started.