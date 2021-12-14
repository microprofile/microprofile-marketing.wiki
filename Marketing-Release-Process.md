
#  Philosophy:

Each release will have a Trainee(s) & Trainer.
For example, the trainee from MP 3.1 will be the trainer for Mp 3.2... etc. 
 
MicroProfile prioritizes scaling its process to enable any interested MicroProfiler to join the Release effort, learn & improve the process and the documentation. 

# Parts to a release 
When a MicroProfile release is scheduled, it needs Technical and Marketing MicroProfilers:

* [Major_or_Minor_Technical_Releases Guidelines](https://wiki.eclipse.org/MicroProfile/SpecRelease/Release#Major_or_Minor_Final_Releases) and 
* Marketing Release Guidelines, below

***

# Timeline

Once the MP Community zeroes on a release date, the technical and marketing release collaboration must align to start the marketing efforts at least 2 work weeks (minimum notice). Preferable 3 work weeks ahead of the release schedule due date. 
**Note:** Weekends do not count for collaboration. 
 
## What MP Marketing Does For Each Release

1. Update MicroProfile presentation and save it in the right folder (technical person)
2. Import the presentation to the landing page and resources page of the website
3. Draft a release announcement blog post using a template (technical person)
4. Update MicroProfile homepage with release announcement design card
5. Edit/Publish release announcement blog post on the MicroProfile Blog
7. Add the blog link announcement to the https://github.com/eclipse/microprofile/releases description (committer)
8. Announce the release on social media using Hootsuite (Twitter, Linkedin, Facebook)
9. Write an update to the MP Community Forum about the release
10. Update the MP Calendar with the Release Date (committer)

## Marketing Repo
For each task listed below, a git issue under the [MP Marketing Repo](https://github.com/eclipse/microprofile-marketing/issues) is required (no exceptions).  **No private collaboration nor private pull**.

[CheckList Git Issue: Platform Release Marketing Request](https://github.com/eclipse/microprofile-marketing/issues/new?assignees=&labels=platform+release+mareking+%3Abulb%3A&template=01-platform-release-marketing-request.md&title=)

1. Update (a task for the technical MicroProfiler) the MicroProfile presentation to contain the new capabilities added/updated by the new release
* Create a sub-directory in the[Releases Directory](https://drive.google.com/open?id=1LgxGyXwOjpJMkWBZZ5eVm8JpfLA7heS4) and name it something that indicates the release, e.g. “[MicroProfile 4.1 Release](https://drive.google.com/drive/u/0/folders/15pQ2xysv9mt-Ne5S7WSyfJD4HJOz3gLG)” folder to host the Presentation and the Announcement’s blog
* Copy the latest MicroProfile presentation to the new sub-directory created in step 1.a. above.
* Submit a git issue: [MPWG Releases]  Release Presentation Update - MP # Release 
* Edit and update the newly created presentation file with the new capabilities and updates of the release. 
* Inform via the git ticket that the Presentation is ready to be imported to the Website, 2 sections: [Landing](https://microprofile.io) page & [Resources](https://microprofile.io/resources/)  page

2. Using (a task for the technical MicroProfiler) the blog announcement template, draft a release announcement blog post
* Make a copy of the [Announcement Template](https://docs.google.com/document/d/1dowvu6jjx-H-mrY0u16EzY7xjc0EHYfsV76816su0OQ/edit)Google Doc (located in [this directory](https://drive.google.com/drive/folders/0B8_67yGf9LkLX096QUdxcTdueWs?resourcekey=0-zCVjDPtS441ppquRx4Xkpg)) Place the newly created file in the sub-directory created in step 1.a. above.
* Submit a git issue [MPWG Releases] Announcement Blog - MP # Release 
* Edit and update the newly created announcement file with the main body, which is the description of what’s * new/modified/updated in the release
* Make sure you are working with other MicroProfilers and that everyone gets the credit at the end of the blog under Editor’s note. 
* Inform the publisher/Editor that the blog has completed its review and ask for publishing with a day/time, if available. 

3. The Editor will publish the updated blog announcement to [MicroProfile Blog](http://microprofile.io/blog)
* Follow the content contribution instructions [Becoming an Author](https://github.com/microprofile/wpsite) if onboarding MicroProfilers into the Release process.

4. Request the update on the MP landing page ([MP Homepage](https://microprofile.io)). 
The design cards can be found in the [Release designs](https://drive.google.com/drive/u/0/folders/1MLxGW3XsLKqKxSbnHFQgUurZ-WCveCAH)
* Submit a new git issue request for [MPWG Release] Design Card for Social Media, Blog announcement and Website 
* Import that new design to the blog announcement header, if you can. Or ask for someone to add the design cart as a blog header for you in an existing git issue related to the Website release update. 
 
5. MicroProfile social media channels advertising follows the [Community Media Support](https://github.com/eclipse/microprofile-marketing/wiki/MP-DevRel---Branding-Resources---Community-Support). 
MP uses Hootsuite to connect to the 3 channels below:
* [Twitter](https://twitter.com/MicroProfileIO) , [LinkedIn](https://www.linkedin.com/company/microprofileio/) & [Facebook](https://www.facebook.com/microprofile.io/). 

By submitting a git issue, for [example](https://github.com/eclipse/microprofile-marketing/issues/542).  Feed the ticket with the media description,  the link of the blog & the date/time of the media publication desired.
 
6. Submit a written update to the [MP Community Forum](https://groups.google.com/g/microprofile) 

# Nice to Keep in Mind & Have

* Keep in mind others’ time. Do not assume the same MicroProfiler helps or needs to help on MP 24/7 Releases. 
* If needed, MP Committers can help you assign git tickets to diverse MicroProfilers, who are watching the Mktg repo. Avoid * assigning tickets when submitting the issues.  By socializing via the Mktg forum the git issues submitted, you will learn who is likely to undertake a respective release. 
* The MP [Calendar](https://calendar.google.com/calendar/u/0/embed?src=gbnbc373ga40n0tvbl88nkc3r4@group.calendar.google.com&ctz=America/Los_Angeles) ought to be updated with the Release Day by a Committer.  Submit a git issue when the Community has chosen the release date to remind us of that. 
* You can and ought to send written updates with the diverse git issues added to the MP[MP Marketing Forum ](https://groups.google.com/g/microprofile-marketing). Especially if there is no movement 3 days (weekdays)
* Join the MP marketing bi-monthly calls & add the tickets under the respective items in the agenda. 


***

If you are participating in an MP Release, remember to submit PR's against this Wiki, new recommendations via git issues. You can help **Improve/Simplify** the Release steps. 
