module: core

MODEL
```ts
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    categoryType: Number,
    name: String,
    desc: String,
    color: String,
    value: Number,
}, { timestamps: true });

```

API:
```ts
router.get("/api/categories", AuthCtrl.checkUserIdToken, upload.none(), CategoryCtrl.getAllCategorys);
router.get("/api/categories/:categoryId", AuthCtrl.checkUserIdToken, upload.none(), CategoryCtrl.getCategory);
router.post("/api/categories", AuthCtrl.checkUserIdToken, upload.none(), CategoryCtrl.createCategory);
router.put("/api/categories/:categoryId", AuthCtrl.checkUserIdToken, upload.none(), CategoryCtrl.updateCategory);
router.delete("/api/categories/:categoryId", AuthCtrl.checkUserIdToken, upload.none(), CategoryCtrl.deleteCategory);


```