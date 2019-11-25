module: billing

MODEL:

```

const schema = new mongoose.Schema({
    salesOrg: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    invoices: [{ type: mongoose.Schema.Types.ObjectId, ref: 'billinginvoices' }],
    totalAmount: Number,
    isPaid: Boolean,
    paidDate:Date,
    note: String,
}, { timestamps: true });

```


API:

```
router.get("/api/commissions", AuthCtrl.checkUserIdToken, CommissionCtrl.getAllCommissions);
router.get("/api/commissions/:commissionId", AuthCtrl.checkUserIdToken, CommissionCtrl.getCommission);
router.post("/api/commissions", AuthCtrl.checkUserIdToken, CommissionCtrl.createCommission); // send only {salesOrg: id} in payload
router.put("/api/commissions/:commissionId", AuthCtrl.checkUserIdToken, CommissionCtrl.updateCommission);
// router.delete("/api/commissions/:commissionId", AuthCtrl.checkUserIdToken, CommissionCtrl.deleteCommission);

```