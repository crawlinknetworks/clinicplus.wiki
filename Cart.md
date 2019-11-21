model: billing

MODEL:

```
const schema = new mongoose.Schema({
    school: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'billingproducts' },
    quantity: Number,
    discountPercent: Number,
    discountAmount: Number,
}, { timestamps: true });

```

API:

```
router.get("/api/carts", AuthCtrl.checkUserIdToken, CartCtrl.getAllCarts);
router.get("/api/carts/:cartId", AuthCtrl.checkUserIdToken, CartCtrl.getCart);
router.post("/api/carts", AuthCtrl.checkUserIdToken, CartCtrl.createCart);
router.put("/api/carts/:cartId", AuthCtrl.checkUserIdToken, CartCtrl.updateCart);
router.delete("/api/carts/:cartId", AuthCtrl.checkUserIdToken, CartCtrl.deleteCart);

```