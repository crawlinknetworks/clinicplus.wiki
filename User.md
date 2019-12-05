module: core

MODEL:
```ts

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    clients: [{ type: mongoose.Schema.Types.ObjectId, ref: 'clients' }], // user is linked to clints of the org
    projects: [{ type: mongoose.Schema.Types.ObjectId, ref: 'projects' }], // user linked to project of the org
    staff: { type: mongoose.Schema.Types.ObjectId, ref: 'employees' }, // user is linked to staff of the org
    name: String,
    email: String,
    phone: String,
    isAdmin: Boolean,
    isSupport: Boolean,
    isSuper: Boolean,
    isSales: Boolean,
    address: String,
    photo: String,
}, { timestamps: true });

```

API
```ts


router.get("/api/users", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.getAllUsers);
router.get("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.getUser);
router.post("/api/users", AuthCtrl.checkUserIdToken, orgUpload.fields([{ name: 'photo', maxCount: 1 } ]), UploadFileCtrl.createUploadFile,  UserCtrl.createUser);
router.put("/api/users/:userId", AuthCtrl.checkUserIdToken,  orgUpload.fields([{ name: 'photo', maxCount: 1 } ]), UploadFileCtrl.createUploadFile, UserCtrl.updateUser);
router.delete("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.deleteUser);




```