# Introduction

We designed and built a basic SWAPR thin client, built from the ground up with AngularJS and SASS to be fast, maintainable, and usable on any device configuration. The application is a full Single Page Application (SPA) with routing implemented via the excellent AngularUI Router and even local storage support for saving offline changes via an Angular Service.

# Functionality

## Dashboard

The dashboard contains at-a-glance information for a student's assignments, grades, and classes. Currently we're simply making a number of `$http` requests to to the appropriate RESTful API to get an array of assignments, grades, classes, etc. and displaying them in the dashboard. Clicking on any item in the dashboard will bring the user to the appropriate page.

**TODO:** Implement a library like Moment.js to display real due date information. Currently it is hard-coded and not using a real `Date()` object.

## Assignments
There are two main types of assignments: uploading and video peer review.

### Uploading
See [Youtube URL Validation](https://github.com/tituswoo/swapr-client/wiki/Fall-2014---Milestone-Report#youtube-url-validation).

### Video Peer Review

The video peer review page is where students will watch a video lab report and grade it based on the 6 criteria given. Each criteria consists of a rating (from 1 to 5), and free form textual feedback. In case the student accidentally closes the peer review tab, or loses his/her internet connection, a copy of all user input is saved in local storage. Additionally, students can revert any changes he/she has made from the last save point.

**TODO:** Submitting peer review is not currently possible. This is something we'll need to work on as the back-end gets to a point where we can start integrating.

## Grades

This page will allow students to view their grades for assignments. Currently, we have written dummy ids for two assignments that uniquely identify these grades. Professor and student grading comments, along with the completed grading rubric and the final grade for each assignment will be included on this page in the future.

## Profile

The profile page is where students can upload a picture of themselves and some personal information they'd like to share with the class, such as their major, class year, and hobbies. Future work on this page might involve including contact information for students. This page populates itself with data pulled from our [Apiary database](https://github.com/tituswoo/swapr-client/wiki/Fall-2014---Milestone-Report#apiary-and-api-consumption).

## Responsive Design

We designed the SWAPR-client to be usable on any screen size. It uses a combination of Bootstrap's grid system and lot of custom SASS to adapt to different screen sizes. One caveat is that the sidebar cannot be shown when the screen is show on the "small" screen size configuration. Mobile viewing was not a priority this terms so we did not invest time adding an "expand" and "collapse" button for the menu. As a consequence, the mobile experience is a bit handicapped.

## Apiary and API Consumption

We used Apiary to design the specs for the RESTful API that we'll consume from the back-end. You can view it here: [SWAPR API Spec](http://docs.swaprapi.apiary.io/). The Apiary service also gives us a nice mock server, which we're currently using to pull data in the app. We design the app such that a single variable can be modified to switch from the mock API to any real API implementation we might use in the future. The goal is to use the Apiary.io API spec as a bridge between our back-end and front-end teams; the back-end team can develop the API for us to consume, and we can then consume it exactly as outlined in the Apiary spec with full confidence and minimal overhead.

## Youtube URL Validation
We implemented an Angular Youtube validation service to ensure students upload valid URLs for their assignments. The service checks the input URL against a set of valid regular expressions for Youtube URLs, and if the URL is valid, it sends the URL to the public Youtube API to check the video id's validity. If the video id is found to belong to a publicly or privately visible video, a frame appears on the video upload page to allow the student to ensure they are uploading the correct video. We used a publicly accessible directive to display the video, which converts the video url or video id into an iframe that displays the video. If the URL does not match a regular expression or the video id is invalid, an error message appears to the student notifying them that the video url is not valid. Further changes to the validation service will include checking on the current uploading state of the video, and if the video is still in the process of being uploaded and is therefore not able to be previewed, the student will be notified accordingly. The video will appear in on the upload page when it has completed uploading.