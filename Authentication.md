The purpose of authentication in LZQ is to enable the Player to associate games with stats and securely access those stats.

Requirements:
- Player can log in using email/password, phone, OAuth
- Player can associate a Game with their User before, during, or after a game (until navigating away)

## Implementation
LZQ FE outsources authentication logic to Firebase, which enables email/password, phone, and OAuth login. Firebase provides LZQ FE with a UID, which is associated with a User object in MongoDB.  
<img width="762" alt="Screenshot 2023-02-06 at 11 39 33 PM" src="https://user-images.githubusercontent.com/45278651/217149853-d1c64531-cde5-478e-9ae0-de352e22d206.png">  
This diagram above illustrates how a user authenticates to get their User object from MongoDB.

### Creating a [User](https://github.com/chinese-board-games/luzhanqi-backend/wiki/Schema#userschema) (lazy User creation)  
A Player authenticates via a modal in LZQ FE. Firebase processes the request. On success, Firebase returns a UID to LZQ FE. The player is now authenticated. If the Player attempts to access User data, LZQ FE makes a POST request to LZQ BE at `/users/:userId` (where userId is the UID), which calls `createUser` to create a User in MongoDB.  
This User object is returned to the LZQ FE and the data is displayed to the Player.

### Getting a Player's data  
A Player authenticates via a modal in LZQ FE. The Player attempts to access User data. LZQ FE makes a GET request to LZQ BE at `/users/:userId`. One of two things might happen:  
1. The Player doesn't have a User associated with their UID.  
This might happen if the player had previously created an account with attempting to access User data.  
LZQ BE calls `getUser` and no user is found. LZQ BE will call `createUser` and return the new User object.
2. The Player has a User object  
LZQ BE calls `getUser` and returns the User object.
