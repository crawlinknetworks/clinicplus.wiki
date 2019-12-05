module: core

MODEL
```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    model: String, // Activity model name, like users, organizations
    action: String, // Action name, update, create, delete operation
    name: String,   // title of the activity
    refId: String,   // _id of the model
    data: {},
}, { timestamps: true });

```

API
```ts

router.get("/api/activities", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.getAllPreferences);
router.get("/api/activities/:activityId", AuthCtrl.checkUserIdToken, upload.none(), PreferenceCtrl.getPreference);

```