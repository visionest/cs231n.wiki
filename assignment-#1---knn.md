### 노트북 파일 경로를 현재 작업 디렉토리로 하기.

#### 별도의 셀에 아래 코드를 추가한다.
```source
%%javascript
var fpath = document.body.attributes['data-notebook-path'].value.replace(/^local/, '/root')
IPython.notebook.kernel.execute("theNoteBookDir = '" + fpath + "'" );
```

#### 그 바로 아래 셀에 아래 코드를 추가한다.
```source
import os
os.chdir(theNoteBookDir)
```

#### 위처럼 해도 동작은 하나 경로 설정하는 정확한 코드는 사실은 다음과 같다.
```source
%%javascript
var fname = document.body.attributes['data-notebook-name'].value
var fpath = document.body.attributes['data-notebook-path'].value.replace(/^local/, '/root').replace(fname, '')
IPython.notebook.kernel.execute("theNoteBookDir = '" + fpath + "'" );
```