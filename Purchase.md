module: purchase

MODEL:

```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    name: String,
    desc: String,
    date: Date,
    salerName: String,
    salerTaxNumber: String,
    taxes: [{ _id: false, name: String, percent: Number, amount: Number }],
    quantity: Number,
    price: Number,
    netAmount: Number,  // quantity * price
    taxAmount: Number,
    totalAmount: Number, // Net amount + tax
}, { timestamps: true });
```

API
```ts
router.get("/api/purchases", AuthCtrl.checkUserIdToken,upload.none(), PurchaseCtrl.getAllPurchases);
router.get("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, upload.none(),PurchaseCtrl.getPurchase);
router.post("/api/purchases", AuthCtrl.checkUserIdToken,upload.none(), PurchaseCtrl.createPurchase);
router.put("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken,upload.none(), PurchaseCtrl.updatePurchase);
router.delete("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, upload.none(),PurchaseCtrl.deletePurchase);

```