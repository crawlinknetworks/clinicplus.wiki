module: core

MODEL:
```ts


```

API
```ts

router.get("/api/users", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), UserCtrl.getAllUsers);
router.get("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.getUser);
router.post("/api/users", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), UserCtrl.createUser);
router.put("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.updateUser);
router.delete("/api/users/:userId", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), UserCtrl.deleteUser);


```