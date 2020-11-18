# Facebook Photo Review Guide

## Purpose:

We intend to build a Facebook app "FB Photo Analyst", wherein Facebook users have the option of running an analysis on their photos, retrieved from their Facebook account. The Google Vision API is used to run Computer Vision Analysis on those user-photos based on their likes and uploaded date. The labels which have the maximum percentage from the google analysis will be selected and get printed as an asset to the photo. By these labels, the user can have a perspective about his likes from his/her followers/friends. So, the user can post the photos according to our app analysis and gain more reach or likes on Facebook.

## Highlights:

Different users will have different analyses based on the type of photos they have with more likes or reach. Every user will get a detailed analysis of what their followers or friends liked photos have in them.
 
## GUI Mock-up Screens:

User has to select date range for photos to be analyzed by our application

![select date](https://user-images.githubusercontent.com/50223742/99532919-ea05aa00-2959-11eb-89bc-3dfb76d8372a.jpg)

**User given option to select from "max" or "min" liked photos**

![selection option](https://user-images.githubusercontent.com/50223742/99530690-7f9f3a80-2956-11eb-85cb-87a7b9ac8f63.jpg)

### MAX linked photo
![](https://raw.githubusercontent.com/dievlone/picBed/master/20201113001121.jpg)

### MIN linked photo
![](https://raw.githubusercontent.com/dievlone/picBed/master/20201113001120.jpg)

**Now, if User selects "Min" liked photo, for ex: the one with 13 likes as shown above, that photo will be fed to Google Vision API**
**Google Vision API will detect the labels on the photo as shown here**
![traffic vision API](https://user-images.githubusercontent.com/50223742/99531285-5af79280-2957-11eb-8edc-ecb1150e1f55.png)

## Sample datastore:
```json
{
	"photo_id": "954839471708381",
	"image_url": "https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/125178955_954839471708381_1839396585296945290_n.jpg?_nc_cat=101&ccb=2&_nc_sid=8bfeb9&_nc_ohc=v6fdrkNpNRsAX9CJ0tY&_nc_ht=scontent-sjc3-1.xx&oh=dc8b43b9b09dfb3d2c46224af806fb01&oe=5FD94382",
	"labels": ["Vehicle", "Metropolitan Area", "Car", "Lane", "TRaffic", "Mode of Transport", "Lighting", "Automotive Lighting"],
	"likes": "13"
}
```



## App Requirements:

* Users should be able to login using their Facebook ID.
* Users must allow the App to access their FB photos.

## App User's Work-flow:

1. To access this Facebook App, the user must give access to their photos and likes to get a review on their image posts or photos.

2. Now the user will choose the date and will also choose the type of photo he wants to be reviewed, it can be a maximum liked photo or a minimum liked 
    photo.   

3. If he chooses a maximum liked photo he will get a review by image analysis google API on the things present in the user's photo.
The user will get a review on what things the user's friends liked most in the user's photo.

4. If he chooses a minimum liked photo he will get a review by image analysis google API on the things present in the user's photo.
The user will get a review on what things the user's friends didn't like much in the user's photo.

5. As per newness for every time user will get a new photo on maximum or minimum liked photo based on the posted date.

### Process:

step 1: Getting all pics of the user from FB

step 2: Those pics will go to datastore

Step 3: Then the app will calculate max and min liked pics and then ask the user to select max or min liked pics as per his/her choice

Step 4: Selected pics are then fed to Google API

Step 5: Google Vision API outputs  labels on pics

Step 6: App gives a brief analysis of that pic based on labels in result
