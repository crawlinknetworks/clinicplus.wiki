module: core

MODEL:
```ts


const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    clients: [{ type: mongoose.Schema.Types.ObjectId, ref: 'clients' }], // user is linked to clints of the org
    projects: [{ type: mongoose.Schema.Types.ObjectId, ref: 'projects' }], // user linked to project of the org
    staff: { type: mongoose.Schema.Types.ObjectId, ref: 'employees' }, // user is linked to staff of the org
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    desig: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    dept: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    manager: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' },
    type: String, // staff, client, ...
    name: String,
    email: String,
    phone: String,
    isAdmin: Boolean,
    isSupport: Boolean,
    isSuper: Boolean,
    isSales: Boolean,
    address: String,
    photo: String,
    empId: String,
    desc: String,
    pAddress: String, // permanent address
    pan: String,
    dl: String, // Driving licence
    aadhar: String,
    uin: String, // PF uniq identity number
    pfAccount: String, // PF account number
    salary: Number,  // Per annum
    dob: Date,
    doj: Date,
    doe: Date,
    resume: String,
    note: String,
    comments: [{
        message: String,
        date: Date,
        staff: { type: mongoose.Schema.Types.ObjectId, ref: 'staffs' },
    }],
    dependents: [{
        _id: false,
        dependentType: String, // Father, Mother, Spouse, Child
        name: String,
        phone: String,
        email: String,
        dob: String,
    }],
    educations: [{
        _id: false,
        name: String,
        year: String,
        mark: Number,
        grade: String,
        percent: String,
        school: String,
    }],
    employers: [{
        _id: false,
        name: String,
        desc: String,
        address: String,
        fromDate: Date,
        toDate: Date,
        salary: Number,  // salary per annum
        isVerified: Boolean,
        note: String,
    }],
}, { timestamps: true });


```

API
```ts

router.get("/api/users", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), UserCtrl.getAllUsers);
router.get("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.getUser);
router.post("/api/users", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), UserCtrl.createUser);
router.put("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), UserCtrl.updateUser);
router.delete("/api/users/:userId", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, upload.none(), UserCtrl.deleteUser);


```