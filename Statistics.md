module: statistic

MODEL

```ts
const STATISTICS: any =
{
    'users.count': UserStatisticCtrl.getTotalUserCount, // Get total user count in the app, access by super admin api,
    'users.org.count': UserStatisticCtrl.getOrgUserCount, // Get user count by org proficed in query or claim,

};
```

API
```ts
router.post("/api/stitistics", AuthCtrl.checkUserIdToken, upload.none(), StatisticCtrl.getStatistics);
```

SAMPLE code
```ts

export const getStatistics = async (req: any, res: Response, next: NextFunction) => {
    const body: any = req.body;
    const tasks: any = {};
    if (body) {
        Object.keys(body).forEach((key: string) => {
            tasks[key] = (cb: any) => {
                cb(null, STATISTICS[key](req, res, next) || 0);
            }
        });
        asynk.parallel(tasks,
            (err: any, results: any) => {
                if (err) {
                    console.error(err);
                    return res.status(500).send({ message: "Error on stastic query", data: err })
                }

                res.send({ message: 'Stastic query Success', data: results });
            })
    } else {
        res.send({ message: 'No data', data: {} });
    }
};

```
