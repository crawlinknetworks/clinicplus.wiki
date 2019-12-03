module: core

MODEL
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
}, { timestamps: true });

```

API
```ts

router.get("/api/org-billings", AuthCtrl.checkUserIdToken, upload.none(), BillingCtrl.getBillings);
router.get("/api/billings", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), BillingCtrl.getAllBillings);
router.get("/api/billings/:billingId", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), BillingCtrl.getBilling);
router.post("/api/billings", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), BillingCtrl.createBilling);
router.put("/api/billings/:billingId", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperOrSalesUser, upload.none(), BillingCtrl.updateBilling);

```