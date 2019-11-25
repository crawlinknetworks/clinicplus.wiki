module: static

MODEL:

```
id:number, // 1,2,3...
gid:number,   // Group id of the feature
title:string,  // name of the feature
permission:number, // defaut permission 1,2,3
group: string, // group name
feature:boolean, //Is feature enabled in enduser
default:boolean,  // Bydefault this feature is enable or not

```

API:

```

router.get("/api/features", AuthCtrl.checkUserIdToken, StaticDataCtrl.getFeatures);

```