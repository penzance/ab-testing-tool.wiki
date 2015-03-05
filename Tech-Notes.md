# Options for Customizing Randomization of Students

The following document was prepared to discuss several potential options for letting administrators of the A/B Testing Tool customize the way in which students were randomized into tracks.  One of the primary design challenges was to both cover the 90% of cases where an administrator would want students sorted into tracks under a simple uniform random distribution and the 10% of cases where an administrator would want to do something much more involved.

Date: 2014-9-23

Author: Benjamin Zagorsky, CTO of Zagaran Software (zags@zagaran.com)

Note 2014-9-24: we decided to move forward with options 1 and 2 while leaving the possibility open for 4 if necessary and appropriate--Marlee

***

## Options for Customizing Randomization of Students

1. GUI
In this option, the user can configure a student randomization scheme through a GUI.  We believe that this option should be available, but limited in scope.  The GUI should only allow the configuration of a weighted randomization of students to tracks, and not anything more complicated.  An open question here is in what format users should be allowed to input weights, with the two best options being: as fractions with a validation error if they do not add up to one, or as numbers that can add up to any total and are normalized to add up to one when tracks are finalized.  The other open question on the GUI is as to whether or not it should allow randomization of students at course-register time (the default being students are randomized as they reach their first intervention point).  This added functionality is largely redundant with the CSV option, and consequently not particularly difficult to include, but also increases the explanation burden of the GUI options significantly.

2. CSV
In this option, the user gets to download a partially completed CSV file of students that require placement into tracks and upload a completed CSV file of students with their track placement.  This has the advantage of being the simplest way of adding students to tracks via a custom means.  The disadvantage is that any students added to the course after the initial CSV upload will not be assigned to a track.  Our recommendation here is to have a daily email go out to a designated course administrator (possibly the one that finalized the course) if new students have been added to the course but are not yet in tracks.  In this case, students that are not yet in a track would see an error page if they tried to access an intervention point.  Furthermore, new students would be added the same way as the original batch: a partially completed CSV file would be available containing a row for each student requiring track assignment, and the completed CSV would be uploaded to finalize tracks.

3. Sandbox
In this option, the user can write code in a sandboxed environment that would be used as a randomization algorithm.  The issue with this is that in the interest of security, the user's code would be only able to interact with a predetermined set of data on each student, making the possible functionality here likely far too limited to justify its construction.  We do not recommend this option; the Reverse-API seems to offer far more control to the user with not that much higher of a setup cost (this is considering the difficulty of learning how to use whatever language and custom interface the sandbox provides).

4. Reverse-API
In this option, the user can create a web application that implements an API specification.  They would provide the A/B testing tool with a URI for their API, and when a track was needed for a student, the A/B testing tool would make a call to the specified URI to determine which track the student was in.  The specification would be that the A/B testing tool would send: the student id, the student lis sourcedid, the course number, and a list of tracks for that course; the A/B testing tool would then expect back: the track the student should be placed in.  If this option is desirable, in addition to implementing the API client in the A/B testing tool, we could create a sample django API server to serve as a reference implementation and for people to clone off of.  Despite that, this option would still probably be simpler for us to implement than the Sandbox, while providing users with more control.  This option, if desired, should probably be implemented as part of phase 3 of the project.
