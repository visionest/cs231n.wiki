===
### 노트북 파일 경로를 현재 작업 디렉토리로 하기.

* 별도의 셀에 아래 코드를 추가한다.
```source
%%javascript
var fname = document.body.attributes['data-notebook-name'].value
var fpath = document.body.attributes['data-notebook-path'].value.replace(/^local/, '/root').replace(fname, '')
IPython.notebook.kernel.execute("theNoteBookDir = '" + fpath + "'" );
```

* 그 바로 아래 셀에 아래 코드를 추가한다.
```source
import os
os.chdir(theNoteBookDir)
```

===
### 별도의 스크립트 실행하여 CIFAR-10 데이터 다운 받기
* 주피터에서 별도의 terminal을 열어서 bash를 실행한다.
* knn.ipynb 노트북 파일이 있는 곳까지 이동하여 아래 명령을 실행한다.
``` source
./cs231n/datasets/get_datasets.sh
```
* 위와 같이 스크립트를 실행하면 약 178M의 데이터를 다운로드 받는다. 
* 다운받은 데이터셋에 대한 추가 설명은 아래 페이지를 참고하라
  * http://www.cs.toronto.edu/~kriz/cifar.html

===
### compute_distances_two_loops 함수 작성하기
* ${WORKING_DIR}/cs231n/classifiers/k_nearest_neighbor.py 파일을 열어서 74번째 라인의 pass 대신 로직 구현해 넣기.