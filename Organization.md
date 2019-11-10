API Module : core

Organization API : /clinicplus/v1/core/api/orgs

Model : 
```
const schema = new mongoose.Schema({
    name: String,
    city: String,
    state: String,
    country: String,
    address: String,
    location: {
        type: { type: String },
        coordinates: []
    },
    contactName: String,
    constactPhone: String,
    contactEmail: String,
    orgType: String,
}, { timestamps: true });
```

API:
```
router.get("/api/orgs", AuthCtrl.checkUserIdToken, OrgCtrl.getAllOrgs);
router.get("/api/orgs/auth-user", AuthCtrl.checkUserIdToken, OrgCtrl.getAllOrgsByUser);
router.get("/api/orgs/:orgId", AuthCtrl.checkUserIdToken, OrgCtrl.getOrg);
router.post("/api/orgs", AuthCtrl.checkUserIdToken, OrgCtrl.createOrg);
router.put("/api/orgs/:orgId", AuthCtrl.checkUserIdToken, OrgCtrl.updateOrg);
router.put("/api/orgs/:orgId", AuthCtrl.checkUserIdToken, OrgCtrl.updateOrg);
```