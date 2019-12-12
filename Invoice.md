Module: order

MODEL:
```ts


const schema = new mongoose.Schema({
    sid: Number,
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },

    note: String,  // note
    date: Date,

    contactName: String,
    contactPhone: String,
    contactEmail: String,

    billingTaxNo: String, // Customer Tax number, GST number
    deliveryAddress: String, // TODO: Customer delivery address
    billingAddress: String, // customer billing address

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
    isManual: { type: Boolean, default: false }, // Is this invoice manually create

    // Payment gateway
    paymentMode: String, // Online/cash/card/UPI
    paymentNote: String, // Payment reference note
    paymentGateway: {
        name: String,  // Payment gateway name razorpay
        txnId: String,  // payment gateway transaction Id
        taxNo: String, // Razorpay GST no is : 29AAGCR4375J1ZU
        txnFee: Number,
        txnCurrency: String,
        txnAmount: Number,
        txnTotalFeeAmount: Number, // txnFeeAmount + txnTaxAmount
        txnFeeAmount: Number,
        txnTaxAmount: Number,
        txnTaxPercent: Number,
        txnResponse: {},
    },

    items: [{
        test: { type: mongoose.Schema.Types.ObjectId, ref: 'tests' },
        name: String,
        desc: String,
        quantity: Number,
        price: Number,
        netAmount: Number,
        totalAmount: Number,
        taxAmount: Number,
        taxPercent: Number,
        taxes: [{
            _id: false,
            name: String,
            percent: Number,
            amount: Number
        }],
    }],

}, { timestamps: true });

```

API:
```ts

router.get("/api/invoices", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.getAllInvoices);
router.get("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.getInvoice);
router.post("/api/invoices", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.createInvoice);
router.put("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.updateInvoice);
router.delete("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.deleteInvoice);

```