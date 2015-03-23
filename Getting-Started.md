# Welcome to the A/B Testing Tool wiki!

## Motivation
Harvard is a leader in both research and higher education. As Harvard changes academic platforms, there are new opportunities to allow course staff and education researchers access to data about how these platforms are used. Data about learning can inform teaching to improve learning outcomes and other success metrics. This enables a cycle of continuous, iterative improvement.

Faculty asked, and we listened. A/B testing can help identify changes in courses that impact the success of students.

## About the tool
The A/B Testing Tool is an open source tool that enables teaching staff and researchers to present two or more variations of their course content to learners in a course. Teaching staff may be interested in using the tool to guide students to different content based on their section or enrollment (i.e. undergraduates vs graduate students). Researchers may be interested in using the tool to conduct A/B tests (also known as split tests, bucket tests, or multivariate tests) where learners are randomly guided to different versions of the same content (i.e. changing the order by which texts and videos are presented).

The A/B Testing Tool complements existing features within Canvas that provide data about how the platform is used. An LTI optimized for Canvas, the A/B Testing Tool:
* divides course enrollment into sets of users that are part of a **track** unique to the course
* applies interventions by displaying different content to each track at **intervention points** throughout the course

For more information, take a look at [these slides].(https://docs.google.com/a/g.harvard.edu/presentation/d/1Yj5ov_hfg5jryGcwVNKqIRDy12ZYmA6kkSLi24zAZRs)

## Installing the tool in a course
If you are interested in using the A/B Testing Tool at Harvard, please contact your local academic support or Harvard's Teaching and Learning Technologies program at tlt_support@harvard.edu.

As an open source tool, anyone is welcome to host a copy of the A/B Testing Tool on their own server. The A/B Testing Tool can be installed in Canvas courses by URL using `{{domain}}/ab-testing/lti/tool_config` to find the automatically generated tool configuration URL, where `{{domain}}` is domain of the server. Similarly, the Django admin interface can be found at `{{domain}}/ab-testing/admin`. 

## Best practices
Here are some tips and tricks to get the most out of the A/B Testing Tool:
* The A/B Testing Tool is designed for Canvas courses using modules and adds content as module items.
* Currently, the A/B Testing Tool only works for users with SIS IDs. If you do not know if your institution uses SIS in Canvas, please contact your local support.
* Identify and create content ahead of time. The A/B Testing Tool does not create course content--it delivers web pages with that content to your learners.
* When adding intervention points as module items, please do not add any extra configuration for the external tool. in particular, please do not change the URL or "Load in a new tab" options. However, module items can have different names than their intervention points. This allows students and learners to view a module item name that can be different from the Intervention Point's name.
* Be transparent with your learners, especially students, and consult with your local IRB if you intend to conduct generalizable research using this tool.


## License
This source code is subject to the terms of the [MIT License] (https://github.com/penzance/ab-testing-tool/blob/master/LICENSE).

## Glossary

### Experiments
Experiments contain all of the functionality necessary for an A/B test: sorting learners, specifying the content that they can view, and providing data about their use of the tool in the experiment.

* A course can have multiple experiments. This allows a course to sort learners into multiple groups by various methods.
• Each experiment has at least two tracks and can have multiple intervention points.
* Starting an experiment finalizes the number of tracks in the experiment and allows learners to be sorted into tracks.

### Tracks
Tracks are sets of students and their paths in the experiment.
* Tracks are unique to each experiment.
* After an experiment has started, learners are sorted into different tracks. They are directed to content specific to their track in the experiment.
* Learners can only be in one track per experiment.
* Each experiment has at least two tracks.

### Intervention Points
Intervention Points are module items with different paths based on tracks
* Intervention points are unique to each experiment.
* Learners view content at intervention points based on their track.
* Intervention points are added as module items to modules in Canvas.

## FAQs
[How do I start using the tool?](http://www.screencast.com/t/EXYS6BAxjE)
After the tool has been installed, admins and instructors can visit it in a Canvas course by clicking on the A/B Testing Tool item in the course navigation. If this is the first time you are visiting the tool in this course, you may need to click "Log in" to grant Canvas permission to give the tool the data it needs to function.

### Who has access to this tool?
Users with instructor enrollments, such as teacher, or any account-level administrative roles are able to access the A/B Tool dashboard.

Users with learner enrollments, such as students, are able to view the intervention point URLs.

### [What is the learner experience of a course using the A/B Tool like?](http://www.screencast.com/t/SF1lI6HL)
The A/B Tool is designed to seamlessly integrate with Canvas for a uniform learner experience. For learners that have been assigned to tracks, intervention points behave just like other module items in Canvas, with the same benefits and limitations.

### How can learners be sorted into tracks?
Learners can be sorted randomly or by uploading a spreadsheet. This is configured on an experiment-by-experiment basis.
