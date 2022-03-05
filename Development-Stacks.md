The main goal is to create a working solution within a few days. With this goal we should not waste time on implementing native apps in the beginning but start with a simple mobile first javascript frontend (possible to run on all mobile phones) and later add the native frontends as well. 
For this purpose I would like to propose using React Bootstrap as initial frontend and implement the backend with Django. 

Please join the development slack channel here: https://join.slack.com/t/dodomuworkspace/shared_invite/zt-14w0gsfz5-8FU54n3NMNe9I4vbzPUH_g

### BACKEND : DJANGO + MARIADB 

Django will be combined with MariaDB as sql server to allow for scalability later 

* https://www.djangoproject.com/
* https://mariadb.org/

## Database Tables 

| Table       | Description | 
|-------------|------|
| userDetails | FamilySizeAdult, FamikySizeChild, familyDetails (text), location, genericneedsoffers (64 bit field - one bit per category), needhelp (false/true), lastTimeOnlineTS, signupTS, pictureBlob  |
| OffersAndRequests | offer=false/true, category, details, location, urgency, pickupordelivery, maxRange, username,state (new, resolved, closed), multihumanHelp (not closed on acceptance), TS lastedit (Timestsmp), TS create  |
| OffersAndRequestsAck |	Location, username, detailstext, TS |
| CategoryList | Name, Id (64 Bit Field — 1 Bit per category)  |
|Later: FriendRequests | FromUserID, ToUserID, state (new, connect), TS |



### FRONTEND : REACT BOOTSTRAP 

With React Bootstrap we ensure that the application can run on all devices - including the fixed desktop PCs of help organizations and all kind of mobile phones available. 

* https://react-bootstrap.github.io/ 

![FrontEnd_File_Structure](https://user-images.githubusercontent.com/98750620/156888646-4ed16090-ef73-4a70-be4b-e4b9088703b0.png)

### FRONTEND #2 - next steps

To allow for fast migration to native apps it is considered to implement native frontends with REACT Native - but only after the base functionality is released with React Bootstrap. However, in case of time available - someone can start to implement a native app using the open interface specification already today(4th march). 

* https://reactnative.dev/


 