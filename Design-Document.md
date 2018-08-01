# MapText
An app that texts a specific number upon the user's arrival at a certain location. Can set multiple locations that can be toggled on and off. 
​
## Audience
People who are often forgetful about texting their loved ones regarding their arrival can benefit from the use of this app, as it will prevent their family from worrying or pestering them about whether or not they arrived. MapText is a good fit for those who run a consistent schedule or rush, so they will have one less thing to worry about upon arrival and can focus on their task at hand. 
​
## Experience
A user opens the app and sees a list with a single location, titled sample location. Clicking on this location shows the user the edit/add view, in which descriptions of how to fill in information. Upon hitting save, the user will return to the home page and create their own location. Filling in the name, description, location (coordinates), and numbers to text for one to several locations, they will close the app. As they arrive at a location, they will open their phone to verify the text sending, and potentially add further locations or toggle pre-existing locations on and off. 
​
# Technical
## Models

### NotificationLocation(? Name may change)
Holds the coordinates and details that represents a particular destination for the user, the name that the user assigns, the description about the location, the message and the numbers to text upon arrival

### User
Holds the information regarding the user, such as locations and other relevant info

​
## Views

### LocationTableViewCell
Contains a label for title, a label for the coordinates, and a switch to turn on and off the notification status

## Controllers

### LocationTableViewController
Displays each location set to text numbers, contains in each cell the name of the location set by users, and a switch to easily turn it on or off.
Clicking on a location segues into LocationDetailViewController
​
### LocationDetailViewController
Displays details about a location, which may include notes, the title set by the user, and the numbers that are set to be text upon arrival at this location
Edit button will segue into EditLocationViewController, in which additional information can be added

###  EditLocationViewController
Allows editing of a selected location, by adding or removing certain numbers, details, or changing descriptions
Used to add or edit location


## Other

### Firebase helper
Saves the user's inputted location and combines email login to allow transfer of accounts between devices and prevent the need to reenter locations.
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Design UI
- Connect UI
- Save user locations
- Retrieve user locations
- Get user current location
- Text number receiving 
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Add firebase to have data saved through device transfer
- Add functionality to enter address rather than coordinates
- Prevent faulty input by checking user input
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Colorize nice
- Animate transitions