module: billing

MODEL:
```
const schema = new mongoose.Schema({
    school: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    salesOrg: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    salesUser: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    order: { type: mongoose.Schema.Types.ObjectId, ref: 'billingorders' },
    commission: { type: mongoose.Schema.Types.ObjectId, ref: 'billingcommissions' },

    invoiceNo: Number,
    note: String,  // note
    date: Date,

    billingTaxNo: String, // Customer Tax number, GST number
    deliveryAddress: String, // TODO: Customer delivery address
    billingAddress: String, // customer billing address

    salesTaxNo: { type: String, default: '29AAHCC0373L1ZE' },  // Saller Tax Number, Crawlink gstin  number,
    salesAddress: { type: String, default: 'Crawlink Networks Pvt Ltd,\n#90, Balaji Complex, 1st Floor,\n3rd Main Kevempu, Kempapura,\nHebbal, Bangalore-560024\nPhone:+918048141415' },

    netAmount: Number, // Actual bill amount
    taxAmount: Number,  // Tax amount, inclusing all taxes.
    totalAmount: Number, // total amount collected, actual bill amount + taxAmount
    paidAmount: Number, // Paid amount collection from customer
    balanceAmount: Number, // Balance amount
    isPaid: { type: Boolean, default: false },
    isCanceled: { type: Boolean, default: false },

    // Payment gateway
    paymentMode: String, // Online/cash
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
        _id: false,
        product: { type: mongoose.Schema.Types.ObjectId, ref: 'billingproducts' },
        name: String,
        desc: String,
        quantity: Number,
        price: Number,
        netPrice: Number,
        total: Number,
        taxes: [{
            _id: false,
            name: String,
            percent: Number,
            amount: Number
        }],
    }],

    // Commission and settlement
    commissionAmount: Number, // commition ammount of the transation
}, { timestamps: true });

```

API:

```
router.get("/api/invoices", AuthCtrl.checkUserIdToken, InvoiceCtrl.getAllInvoices);
router.get("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, InvoiceCtrl.getInvoice);
router.post("/api/invoices", AuthCtrl.checkUserIdToken, InvoiceCtrl.createInvoice);
router.put("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, InvoiceCtrl.updateInvoice);
router.delete("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, InvoiceCtrl.deleteInvoice);
```
