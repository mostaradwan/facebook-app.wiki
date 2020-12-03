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


![1](https://user-images.githubusercontent.com/50223742/100992892-907cae00-3509-11eb-8900-a05c167b01de.png)


![2](https://user-images.githubusercontent.com/50223742/100992903-94103500-3509-11eb-85b1-1457349157fc.png)


![3](https://user-images.githubusercontent.com/50223742/100992934-9a061600-3509-11eb-99f2-fb8d969dfc7e.png)


![4](https://user-images.githubusercontent.com/50223742/100992952-9ffbf700-3509-11eb-83b5-bfd1a49a1e8e.png)


![5](https://user-images.githubusercontent.com/50223742/100992962-a38f7e00-3509-11eb-83f6-63e3b317d729.png)


![6](https://user-images.githubusercontent.com/50223742/100992970-a7bb9b80-3509-11eb-9b6f-d18de0f63886.png)


![7](https://user-images.githubusercontent.com/50223742/100992982-aab68c00-3509-11eb-859b-49807f47a463.png)


![8](https://user-images.githubusercontent.com/50223742/100992990-ae4a1300-3509-11eb-9a1b-93ef323ab8b4.png)


![9](https://user-images.githubusercontent.com/50223742/100993009-b43ff400-3509-11eb-9045-cc67c8e5722f.png)


![10](https://user-images.githubusercontent.com/50223742/100993029-b904a800-3509-11eb-84c3-17aa240fc91b.png)


![11](https://user-images.githubusercontent.com/50223742/100993039-bdc95c00-3509-11eb-9450-626d66b31821.png)


In order to be more realistic and see working of our app in real world, we asked one of our friends to use the app through his fb id and send us the screenshots of his usage and results, as follows:





### 4) GAE Issues & GAE Datastore

### 5)

### 6)

### 7)

### 8)