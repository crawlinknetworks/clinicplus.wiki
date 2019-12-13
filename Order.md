
module: order

MODEL;

```ts

const schema = new mongoose.Schema({
    sid: Number,
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    doctor: { type: mongoose.Schema.Types.ObjectId, ref: 'doctors' },
    patient: { type: mongoose.Schema.Types.ObjectId, ref: 'patients' },
    orderNo: Number,
    doctorName: String,
    doctorId: Number,
    patientName: String,
    patientAge: String,
    patientGender: String,
    patientId: Number,
    patientAddress: String,
    items: [{
        test: { type: mongoose.Schema.Types.ObjectId, ref: 'tests' },
        hasSample: Boolean,   // blod sample collected or not
        sampleAt: Date,
        discountAmount: Number,
        discountPercent: Number,
        taxes: [{ name: String, percent: Number, amount: Number }],
        taxAmount: Number,
        taxPercent: Number,
        total: Number,
    }],
    discountPercent: Number,
    discountAmount: Number,
    taxPercent: Number,
    taxAmount: Number,
    total: Number,
    paid: Number,
    outstanding: Number,
    isPaid: Boolean,
    status: String,  // Draft, Processing, Ready, Close
    note: String,
    remarks: String,
    printedAt: Date,
    orderAt: Date,
    sampleAt: Date,
}, { timestamps: true });
```

API
```ts
router.get("/api/orders", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.getAllOrders);
router.get("/api/orders/:orderId", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.getOrder);
router.post("/api/orders", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.createOrder);
router.put("/api/orders/bulk", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.updateOrderBulk);
router.delete("/api/orders/bulk", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.deleteOrderBulk);
router.put("/api/orders/:orderId", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.updateOrder);
router.delete("/api/orders/:orderId", AuthCtrl.checkUserIdToken, upload.none(), OrderCtrl.deleteOrder);

```
