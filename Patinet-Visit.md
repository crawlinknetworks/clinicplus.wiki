
module: patient

MODEL:

```ts

const schema = new mongoose.Schema({
    sid: { type: Number, },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    patient: { type: mongoose.Schema.Types.ObjectId, ref: 'patients', },
    doctor: { type: mongoose.Schema.Types.ObjectId, ref: 'doctors', },
    appoientment: { type: mongoose.Schema.Types.ObjectId, ref: 'patientappoientments', },
    date: { type: Date, default: new Date() },
    time: { type: Number, default: utils.currentMinutes() }, // minutes of the day
    patinetName: { type: String, trim: true, },
    patinetPhone: { type: String, trim: true, },
    patinetEmail: { type: String, trim: true, },
    patinetAge: { type: Number, },
    patinetAddress: { type: String, trim: true, },
    note: { type: String, trim: true, },
}, { timestamps: true });

```


API:

```ts
router.get("/api/patient-visits", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientVisitCtrl.getAllPatientVisits);
router.get("/api/patient-visits/:patientVisitId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientVisitCtrl.getPatientVisit);
router.post("/api/patient-visits", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientVisitCtrl.createPatientVisit);
router.put("/api/patient-visits/:patientVisitId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientVisitCtrl.updatePatientVisit);
router.delete("/api/patient-visits/:patientVisitId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientVisitCtrl.deletePatientVisit);


```