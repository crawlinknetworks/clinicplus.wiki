module: report

MODEL

```ts
const REPORTS: any =
{
    'users.count': UserReportCtrl.getTotalUserCount, // query: | Get total user count in the app, access by super admin api,
    'org.users.count': UserReportCtrl.getOrgUserCount, // query: org | Get user count by org proficed in query or claim,
    'org.users.active.count': UserReportCtrl.getOrgActiveUserCount, // query: org | Get active user count by org proficed in query or claim,
    'org.users.inactive.count': UserReportCtrl.getOrgInactiveUserCount, // query: org | Get inactive user count by org proficed in query or claim,
    'users.active.report': UserReportCtrl.getAllOrgActiveUsersReport, // query:  | Get  active user by orgcount by org  report,

    'org.patho.orders.count': PathoOrderReportCtrl.getOrgOrderCount,
    'org.patho.orders.count.today': PathoOrderReportCtrl.getOrgOrderCount,
    'org.patho.orders.count.week': PathoOrderReportCtrl.getOrgOrderCountWeek,
    'org.patho.orders.count.month': PathoOrderReportCtrl.getOrgOrderCountMonth,
    'org.patho.orders.count.year': PathoOrderReportCtrl.getOrgOrderCountYear,


    'org.patho.orders.amount.today': PathoOrderReportCtrl.getOrgOrderAmountToday,
    'org.patho.orders.amount.yesterday': PathoOrderReportCtrl.getOrgOrderAmountToday,
    'org.patho.orders.amount.week': PathoOrderReportCtrl.getOrgOrderAmountWeek,
    'org.patho.orders.amount.month': PathoOrderReportCtrl.getOrgOrderAmountMonth,
    'org.patho.orders.amount.month.prev': PathoOrderReportCtrl.getOrgOrderAmountPrevMonth,
    'org.patho.orders.amount.year': PathoOrderReportCtrl.getOrgOrderAmountYear,
    'org.patho.orders.amount.year.prev': PathoOrderReportCtrl.getOrgOrderAmountPrevYear,

    'org.patho.orders.amount.daily.week': PathoOrderReportCtrl.getOrgOrderAmountDailyWeek,
    'org.patho.orders.amount.daily.month': PathoOrderReportCtrl.getOrgOrderAmountDailyMonth,
    'org.patho.orders.amount.monthly': PathoOrderReportCtrl.getOrgOrderAmountMonthly,
    'org.patho.orders.amount.monthly.prev': PathoOrderReportCtrl.getOrgOrderAmountMonthlyPrevYear,
    'org.patho.orders.amount.yearly': PathoOrderReportCtrl.getOrgOrderAmountYearly,


    'org.expenses.amount.today': ExpenseReportCtrl.getOrgExpenseAmountToday,
    'org.expenses.amount.yesterday': ExpenseReportCtrl.getOrgExpenseAmountYesterday,
    'org.expenses.amount.week': ExpenseReportCtrl.getOrgExpenseAmountWeek,
    'org.expenses.amount.month': ExpenseReportCtrl.getOrgExpenseAmounMonth,
    'org.expenses.amount.month.prev': ExpenseReportCtrl.getOrgExpenseAmountPrevMonth,
    'org.expenses.amount.year': ExpenseReportCtrl.getOrgExpenseAmountYear,
    'org.expenses.amount.year.prev': ExpenseReportCtrl.getOrgExpenseAmountPrevYear,

    'org.expenses.amount.monthly': ExpenseReportCtrl.getOrgExpenseAmountMonthly,
    'org.expenses.amount.monthly.prev.year': ExpenseReportCtrl.getOrgExpenseAmountMonthlyPrevYear,
    'org.expenses.amount.yearly': ExpenseReportCtrl.getOrgExpenseAmountYear,


    'org.purchases.amount.today': PurchaseReportCtrl.getOrgPurchaseAmountToday,
    'org.purchases.amount.yesterday': PurchaseReportCtrl.getOrgPurchaseAmountYesterday,
    'org.purchases.amount.week': PurchaseReportCtrl.getOrgPurchaseAmountWeek,
    'org.purchases.amount.month': PurchaseReportCtrl.getOrgPurchaseAmounMonth,
    'org.purchases.amount.month.prev': PurchaseReportCtrl.getOrgPurchaseAmountPrevMonth,
    'org.purchases.amount.year': PurchaseReportCtrl.getOrgPurchaseAmountYear,
    'org.purchases.amount.year.prev': PurchaseReportCtrl.getOrgPurchaseAmountPrevYear,

    'org.purchases.amount.monthly': PurchaseReportCtrl.getOrgPurchaseAmountMonthly,
    'org.purchases.amount.monthly.prev.year': PurchaseReportCtrl.getOrgPurchaseAmountMonthlyPrevYear,
    'org.purchases.amount.yearly': PurchaseReportCtrl.getOrgPurchaseAmountYear,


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
