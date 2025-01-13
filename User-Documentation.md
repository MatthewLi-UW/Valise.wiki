## Installation Guide
Click the latest release in the README and download the release APK file. If using an Android Virtual Device (AVD) or Emulator, follow the following steps.
  1. Start the AVD by opening Android Studio, and click the green arrow on the toolbar. Ensure Medium Phone API 35 (the default) is selected. This should be the default.
  2. If it is not, open the Device Manager tab on the rightmost toolbar. Click +, select Medium Phone, and API level 35, and create a new AVD.
  3. Drag the APK to the home screen once the AVD is loaded.

If running on a physical device, the following steps vary from device to device, but usually follow the following:
  1. Open Settings 
  2. Navigate to Security or Privacy 
  3. Enable the Install unknown apps or Unknown sources option
  4. Navigate to the downloaded APK file using the File manager, and tap to install.

## Landing Page
The landing page offers two ways to use our app:
 
**Google Log-in**
By continuing with logging in or signing up with a Goggle account, the user is allowed to share an itinerary with another user (also signed-in with a Goggle account) and have an itinerary shared and sent to them

**Guest Log-in**
By continuing as a guest, the users will still be able to save itineraries onto their device as well as share itineraries with other users that are signed-in with a Goggle account but they will not be able to have itineraries shared with them.

![image](https://github.com/user-attachments/assets/716b5d71-1cb9-491c-8b31-ad0a1f4dfd7f)


## My Trips Page
The My Trips page displays all the trips made by the user with the most recently edited trips at the top. The image for each trip is of the first city in that trip and there is a pencil icon on the top right which allows you to edit the details of the event or delete it. If you click delete, it will prompt a confirmation message. In the top right corner of the page, there is a signout button that allows the user to sign out of their account. 

![image](https://github.com/user-attachments/assets/479ed036-2058-4481-a28f-1b62cab76f4f)
![image](https://github.com/user-attachments/assets/b6183c8d-4c38-44c9-94dc-9ee16cff41ab)
![image](https://github.com/user-attachments/assets/b42d8ccc-6170-421c-bf98-acd315885f4c)

## Add a Trip/ Edit Trip Menu
There is also an “Add a new trip” button which opens a menu to add details about your trip including Trip Name, Trip Description (optional) and an Add City button which allows you to add multiple cities in a trip. For each city, you need to choose a city name - which autofills with location address - and a start date and end date which you can choose by selecting dates in a pop-up calendar. When you click edit event, this view will be prefilled with the contents of the existing trip details which you can edit and save. 

![image](https://github.com/user-attachments/assets/44a144c5-e5ba-48ec-85f3-61adb4343956)
![image](https://github.com/user-attachments/assets/0b8947d9-8b3b-4d58-9268-a673cef416bf)

## Trip Overview Page
The Trip Overview page will generate a date box for each date entered when creating a trip and it will include the date, location, and preview of the top events under the date. When you tap on a date box, it will expand with all the events under that date and an + icon to allow you to add more events. 

![image](https://github.com/user-attachments/assets/f873a47c-a6d3-4b4e-8efd-c567d50699e0)
![image](https://github.com/user-attachments/assets/01792187-f8e2-4e8a-80ca-303f1276bcbf)

When you click on the + icon, it will pop up with an add event menu allowing you to add details about the event. 
Specifically, the event name, location (that autocompletes with real locations), description, and a checkbox for whether the event is timed or not - if this checkbox is not checked, there will be no place to enter a start time and end time. There will also be a place to attach documents to the event. This is useful if the event is checking in to a hotel (attach hotel booking papers), boarding a flight (attach boarding pass), going to a museum (attach museum tickets), and more! Once you create an event, it will generate an event box with all the details which can be reordered by dragging. On the right, there are 4 icons: expand toggle, location icon, documents icon and edit icon. The expand toggle allows the user to expand the event box to display all the details. The documents icon pops up a list of the documents attached to the event, the edit icon allows you to edit the details of the event box or delete it and the location icon redirects the user to a pin of the event location in the Map Page. 

![image](https://github.com/user-attachments/assets/0b6e5748-0bcb-4876-bfc8-350686af686f)
![image](https://github.com/user-attachments/assets/1c6ed21d-5633-4759-8a2a-6cf4d795c2bc)

On the top right, there is a hamburger menu which reveals 3 icons: map icon, documents icon and share icon. The map icon opens the map page, the documents icon shows all the documents from all the events under the trip and the share icon prompts a share pop-up asking for the email of another user that the user wants to share with. When you share a trip, all the users can edit all aspects of the trip and they will be updated for the other users’ accounts. 

![image](https://github.com/user-attachments/assets/c978815e-61ac-4b0a-8317-7a00d09d7097)

## Map Page
The map page pins the location of all the events in the trip. When opening the map page, it will zoom in on the scope of the trip with all the pins which can be filtered by date through the filter icon on the top left. When you click on a pin, the details of the event associated with it will slide up on the bottom. To return to the trip page, use the back button. 

![image](https://github.com/user-attachments/assets/2d1bfee8-a015-477b-a578-784cd06313d1)
![image](https://github.com/user-attachments/assets/7453aaac-9a03-4bdc-a77e-5b52f3445b20)