module: billing

MODEL: 
```ts
const schema = new mongoose.Schema({
    name: String,
    desc: String, // description will, one line information
    details: String, // details is complete details of the product
    productNo: Number,
    productType: String,        // plan, service, device
    productSubType: Number,     // Product type, Any other sub type we need to mention as a number
    code: String,               // Product code
    quantity: Number,
    price: Number,
    purchagePrice: Number,
    allowedFeatures: [Number],

    maxDiscountPercent: Number,
    discountPercent: Number,
    discountAmount: Number,
    commissionPercent: Number,
    commissionAmount: Number,

    // define products rate and commission per salesOrg
    salesOrgs: [{
        salesOrg: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
        salesUser: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
        maxDiscountPercent: Number,
        discountPercent: Number,
        discountAmount: Number,
        commissionPercent: Number,
        commissionAmount: Number,
    }],

    taxes: [
        {
            _id: false,
            name: String,
            percent: Number,
        }
    ],

    billingFields: [{
        _id: false,
        productKey: String,         // Product collecction: quantity
        billingKey: String,         // Ref key of billing collection: smsBalance
        operation: String,          // How it will react in billing collection: add, replace, extend
        fieldType: String,          // Value type: number, days,
        value: Number,              // Default/Fallback value of the product billing fields : 1, 100, ...
    }],
    banner: String,

    isActive: Boolean,
    canChangeDiscont: Boolean,      // At the time of billing, discount can be updated by admin or sales person
    canChangeQuantity: Boolean,     // Can change quentity by Biller,

    // Old values, we may not use this on new implementation
    requestCredit: Number,
    storageCredit: Number,
    smsCredit: Number,
    emailCredit: Number,
    sitePageCredit: Number,
    siteTicketCredit: Number,
    voiceSmsCredit: Number,
    validity: String,
    cancelPolicy: String,
    docSize: Number,
}, { timestamps: true });
```

API:
```ts
router.get("/api/products", AuthCtrl.checkUserIdToken, upload.none(), ProductCtrl.getAllProducts);
router.get("/api/products/:productId", AuthCtrl.checkUserIdToken, upload.none(), ProductCtrl.getProduct);
router.post("/api/products", AuthCtrl.checkUserIdToken, productUpload.fields([{ name: 'banner', maxCount: 1 }]), UploadFileCtrl.createUploadFile, ProductCtrl.createProduct);
router.put("/api/products/:productId", AuthCtrl.checkUserIdToken, productUpload.fields([{ name: 'banner', maxCount: 1 }]), UploadFileCtrl.createUploadFile, ProductCtrl.updateProduct);
// router.put("/api/products/:productId/banner", AuthCtrl.checkUserIdToken, ProductCtrl.updateProductBanner);
router.delete("/api/products/:productId", AuthCtrl.checkUserIdToken, upload.none(), ProductCtrl.deleteProduct);


```
