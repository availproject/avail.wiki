## Transaction Custom IDs

Here is the table of custom IDs for invalid transaction errors:

| Custom ID | Name                 | Description |
| --------- | -------------------- | ----------- |
| 137       | InvalidAppId         | The given `AppId` is not yet registered |
| 138       | ForbiddenAppId       | The extrinsic is not available for the given `AppId` |
| 139       | MaxRecursionExceeded | The maximum recursion was reached for a call with `AppId != 0` |
