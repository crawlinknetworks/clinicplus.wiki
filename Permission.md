module: core

MODEL

```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    roles: [{
        _id: false,
        fid: Number,    // feature id
        perm: Number,   // permission 1,2,3,4,5,
    }],
}, { timestamps: true });

```

API
```ts
router.get("/api/user-permissions", AuthCtrl.checkUserIdToken, upload.none(), PermissionCtrl.getUserPermission);
router.get("/api/permissions", AuthCtrl.checkUserIdToken, upload.none(), PermissionCtrl.getAllPermissions);
router.get("/api/permissions/:permissionId", AuthCtrl.checkUserIdToken, upload.none(), PermissionCtrl.getPermission);
router.post("/api/permissions", AuthCtrl.checkUserIdToken, upload.none(), PermissionCtrl.createPermission);
router.put("/api/permissions/:permissionId", AuthCtrl.checkUserIdToken, upload.none(), PermissionCtrl.updatePermission);
router.delete("/api/permissions/:permissionId", AuthCtrl.checkUserIdToken, upload.none(), PermissionCtrl.deletePermission);

```