module: core

MODEL:

```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    smsBalance: { type: Number, default: 0 },           // Remaining sms Balance
    usersLimit: { type: Number, default: 0 },           // allocated users count
    subExpiryAt: { type: Date, defaut: new Date() },      // Subscription expiry date
    allowedUsers: { type: Number, default: 10 },           // allocated users count
    allowedFeatures: [Number],
    plan: String,
    planExpiryAt: { type: Date, defaut: new Date() },      // Subscription expiry date
    billingAddress: String,
    billingTaxNo: String, // GST No
}, { timestamps: true });

```

API
```ts

router.get("/api/settings", AuthCtrl.checkUserIdToken, upload.none(), SettingCtrl.getSetting);
router.get("/api/settings/:settingId", AuthCtrl.checkUserIdToken, SettingCtrl.getSetting);
//  router.get("/api/settings", AuthCtrl.checkUserIdToken, upload.none(), SettingCtrl.getAllSettings);
// router.post("/api/settings", AuthCtrl.checkUserIdToken, orgUpload.fields([{ name: 'reportHeader', maxCount: 1 }, { name: 'reportFooter', maxCount: 1 }]), UploadFileCtrl.createUploadFile, SettingCtrl.createSetting);
router.put("/api/settings/:settingId", AuthCtrl.checkUserIdToken, orgUpload.fields([{ name: 'reportHeader', maxCount: 1 }, { name: 'reportFooter', maxCount: 1 }]), UploadFileCtrl.createUploadFile, SettingCtrl.updateSetting);

```