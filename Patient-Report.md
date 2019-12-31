
module: patient

MODEL:

```ts
 
const schema = new mongoose.Schema({
    sid: { type: Number, },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    patient: { type: mongoose.Schema.Types.ObjectId, ref: 'patients', },
    doctor: { type: mongoose.Schema.Types.ObjectId, ref: 'doctors', },
    visit: { type: mongoose.Schema.Types.ObjectId, ref: 'patientvisits', },
    problem: { type: String, trim: true, },
    test: { type: String, trim: true, },
    medicine: { type: String, trim: true, },
    remark: { type: String, trim: true, },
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
 
router.get("/api/patient-reports", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientReportCtrl.getAllPatientReports);
router.get("/api/patient-reports/:patientReportId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientReportCtrl.getPatientReport);
router.post("/api/patient-reports", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientReportCtrl.createPatientReport);
router.put("/api/patient-reports/:patientReportId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientReportCtrl.updatePatientReport);
router.delete("/api/patient-reports/:patientReportId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientReportCtrl.deletePatientReport);


```