# Authentication

The purpose of authentication in LZQ is to enable the Player to associate games with stats and securely access those stats.

Requirements:
- Player can log in using email/password, phone, OAuth
- Player can associate a Game with their User before, during, or after a game (until navigating away)

## Implementation
LZQ FE outsources authentication logic to Firebase, which enables email/password, phone, and OAuth login. Firebase provides LZQ FE with a UID, which is associated with a User object in MongoDB.  
<img width="762" alt="Screenshot 2023-02-06 at 11 39 33 PM" src="https://user-images.githubusercontent.com/45278651/217149853-d1c64531-cde5-478e-9ae0-de352e22d206.png">  
This diagram above illustrates how a user authenticates to get their User object from MongoDB.