
module: patient

MODEL:

```ts
const schema = new mongoose.Schema({
    sid: { type: Number, },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    patient: { type: mongoose.Schema.Types.ObjectId, ref: 'patients', },
    doctor: { type: mongoose.Schema.Types.ObjectId, ref: 'doctors', },
    visit: { type: mongoose.Schema.Types.ObjectId, ref: 'patientvisits', },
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
router.get("/api/patient-appoientments", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientAppoientmentCtrl.getAllPatientAppoientments);
router.get("/api/patient-appoientments/:patientAppoientmentId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientAppoientmentCtrl.getPatientAppoientment);
router.post("/api/patient-appoientments", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientAppoientmentCtrl.createPatientAppoientment);
router.put("/api/patient-appoientments/:patientAppoientmentId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientAppoientmentCtrl.updatePatientAppoientment);
router.delete("/api/patient-appoientments/:patientAppoientmentId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, PatientAppoientmentCtrl.deletePatientAppoientment);


```