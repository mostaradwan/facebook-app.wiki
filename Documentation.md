### 1) Introduction

Name : Facebook Review Guide
FB Application URL:https://developers.facebook.com/apps/2404782669818429/dashboard/ 
GAE URl: https://project1-295919.wl.r.appspot.com/


### 2) Description

This Facebook app called “Facebook Photo Review guide” allows Facebook users to run an analysis on their photos, retrieved from their Facebook account. The Google Vision API is used to detect "labels" on selected photos. Based on those labels, our application will provide a brief analysis report to user, which will give an insight on the likes from his/her followers/friends. A date range selection is also used here which will allow users to select the date range in which the analysis should be done on their photos.
This application will enable user to take and upload more photos related to the labels detected on maximum liked photos and avoid uploading those which have labels with less/minimum likes. So, the user can post the photos by keeping in mind our app analysis and gain more reach, likes and followers on Facebook.

This is  a screenshot of our shared Github repository:


![git](https://user-images.githubusercontent.com/50223742/100991329-bbfe9900-3507-11eb-9a12-5f978b6f7a87.png)


This a screenshot of commit history on our Gitthib page:


![commit](https://user-images.githubusercontent.com/50223742/100991403-ce78d280-3507-11eb-84c5-6911b2dc69bb.png)


Filenames with their description is as follows:

Maxphoto.jsp displays maximum liked photos in user's fb account

Minphotos.jsp displays minimum liked photos in user's fb account

maxPhotsAnalytics.jsp gets labeled analysis for the maximum liked photos from Google Vision API

getData.java is used to parse the json response from Vision api. It gets the data we need and stores on Google Datastore

MaxPhotos.java filters the max liked photo and date then sends to front-end of application

MinPhotos.java filters the minimum liked photo and date selected then sends them to front-end of application4

MaxPhotosAnalytics.java gets the Google Vision API result based on the image url
  

### 3) Demonstration of Application working



In order to be more realistic and see working of our app in real world, we asked one of our friends to use the app through his fb id and send us the screenshots of his usage and results, as follows:





### 4) GAE Issues & GAE Datastore

### 5)

### 6)

### 7)

### 8)