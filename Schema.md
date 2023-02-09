These Schema describes records stored in DB (currently MongoDB).  

## UserSchema

The `UserSchema` in TypeScript:
```
const UserSchema = new Schema<IUser>(
    {
        uid: String,
        rank: Number,
        games: [],
    },
    { timestamps: true },
);
```

Mongoose creates two fields called `createdAt` and `updatedAt`, which can be used as the only parameter to JS `Date()` to create a `Date` object.  

`games` is a list of `_id` of games (this is a feature of MongoDB). The purpose of this list is to allow lookup of each game when the Player accesses the UserModal. Each Game will require an API request to the backend. Eventually we will make this list lazy-loadable.

## GameSchema

The `GameSchema` in TypeScript:
```
const GameSchema = new Schema<IGame>(
    {
        room: String,
        host: String,
        players: [],
        hostId: String,
        clientId: String,
        moves: [],
        turn: Number,
        board: [],
    },
    { timestamps: true },
);
```

Mongoose creates two fields called `createdAt` and `updatedAt`, which can be used as the only parameter to JS `Date()` to create a `Date` object.