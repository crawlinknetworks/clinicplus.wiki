
module: order

MODEL;

```ts

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    doctor: { type: mongoose.Schema.Types.ObjectId, ref: 'doctors' },
    patient: { type: mongoose.Schema.Types.ObjectId, ref: 'patients' },
    invoiceNo: Number,
    note: String,  // note
    date: Date,

    billingTaxNo: String, // Customer Tax number, GST number
    deliveryAddress: String, // TODO: Customer delivery address
    billingAddress: String, // customer billing address

    contactName: String,  // Billing contact info
    contactPhone: String,
    contactEmail: String,

    salesTaxNo: { type: String, },  // Saller Tax Number, Crawlink gstin  number,
    salesAddress: { type: String, },

    netAmount: Number, // Actual bill amount
    taxPercent: Number,
    taxAmount: Number,  // Tax amount, inclusing all taxes.
    totalAmount: Number, // total amount collected, actual bill amount + taxAmount
    paidAmount: Number, // Paid amount collection from customer
    balanceAmount: Number, // Balance amount
    isPaid: { type: Boolean, default: false },
    isCanceled: { type: Boolean, default: false },

    doctorName: String,
    doctorNo: Number,
    patientName: String,
    patientAge: String,
    patientGender: String,
    patientNo: Number,
    patientAddress: String,

    items: [{
        test: { type: mongoose.Schema.Types.ObjectId, ref: 'tests' },
        testResult: {},

        taxAmount: Number,
        totalAmount: Number,
        quantity: Number,
        price: Number,
        netAmount: Number,
        taxes: [{
            _id: false,
            name: String,
            percent: Number,
            amount: Number
        }],
    }],

    status: String,  // Draft, Processing, Ready, Close
    remarks: String,
    printedAt: Date,  // For lab test report
    orderAt: Date,  // For lab test report
    sampleAt: Date,  // For lab test report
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
