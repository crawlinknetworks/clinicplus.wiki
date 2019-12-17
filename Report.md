module: report

MODEL

```ts
const REPORTS: any =
{
    'users.count': UserStatisticCtrl.getTotalUserCount, // query: | Get total user count in the app, access by super admin api,
    'org.users.count': UserStatisticCtrl.getOrgUserCount, // query: org | Get user count by org proficed in query or claim,
    'org.users.active.count': UserStatisticCtrl.getOrgActiveUserCount, // query: org | Get active user count by org proficed in query or claim,
    'org.users.inactive.count': UserStatisticCtrl.getOrgInactiveUserCount, // query: org | Get inactive user count by org proficed in query or claim,
    'users.active.report': UserStatisticCtrl.getAllOrgActiveUsersReport, // query:  | Get  active user by orgcount by org  report,
};

```

API
```ts
router.post("/api/reports", AuthCtrl.checkUserIdToken, upload.none(), StatisticCtrl.getStatistics);
```

SAMPLE code
```ts


export const getReports = async (req: any, res: Response, next: NextFunction) => {
    let fields = null;
    if (req.query.fields) {
        fields = req.query.fields.split(',');
    }
    const tasks: any = {};
    if (fields && fields.length) {
        fields.forEach((field: string) => {
            tasks[field] = (cb: any) => {
                if (REPORTS[field]) {
                    (async () => {
                        cb(null, await REPORTS[field](req, res, next) || 0);
                    })();
                } else {
                    cb(new Error('Field not present : ' + field));
                }
            }
        });
        asynk.parallel(tasks,
            (err: any, results: any) => {
                if (err) {
                    console.error(err);
                    return res.status(500).send({ message: "Error on report query", data: err })
                }

                res.send({ message: 'Report query Success', data: results });
            })
    } else {
        res.send({ message: 'No data', data: {} });
    }
};




```
