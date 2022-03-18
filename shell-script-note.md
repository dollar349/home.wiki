# bash
* `${0##*/}`   	   : 此 script 的檔名
* ``` `basename $0` ```  : 此 script 的檔名
* 此 script 的路徑
  ```
  #!/bin/sh
  ABSPATH=$(readlink -f "$BASH_SOURCE")
  SCRIPTPATH=$(dirname "$ABSPATH")
  ```
# sed
### 更換 aaa=後的資料
`sed 's/aaa=.*/aaa=xxx/'`
