module: core

MODEL:

```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    smsSenderId: String,
    reportHeader: String,
    reportFooter: String,
    enabledFeatures: [Number],
    billingAddress: String,
    billingTaxNo: String,
    contactName: String,
    contactEmail: String,
    contactPhone: String,
}, { timestamps: true });

```

API
```ts

router.get("/api/org-settings", AuthCtrl.checkUserIdToken, upload.none(), SettingCtrl.getOrgSetting);
// router.put("/api/settings/:settingId", AuthCtrl.checkUserIdToken, SettingCtrl.updateSetting);
router.get("/api/settings", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), SettingCtrl.getAllSettings);
router.post("/api/settings", AuthCtrl.checkUserIdToken, orgUpload.fields([{ name: 'reportHeader', maxCount: 1 }, { name: 'reportFooter', maxCount: 1 }]), UploadFileCtrl.createUploadFile, SettingCtrl.createSetting);
router.put("/api/settings/:settingId", AuthCtrl.checkUserIdToken, orgUpload.fields([{ name: 'reportHeader', maxCount: 1 }, { name: 'reportFooter', maxCount: 1 }]), UploadFileCtrl.createUploadFile, SettingCtrl.updateSetting);

```