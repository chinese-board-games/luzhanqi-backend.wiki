## UserSchema
This Schema describes the record stored in DB (currently MongoDB).  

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

`games` is a list of `_id` of games (this is a feature of MongoDB).