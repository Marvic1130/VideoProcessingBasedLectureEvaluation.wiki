# 20221130 진행상황
## 백엔드 진행상황
강의평가 db구축 및 api설정
![강의평가1](https://user-images.githubusercontent.com/96903384/204798182-fcf2a455-1cb8-4ba4-b29a-748d52b38ee5.PNG)
![웹프로그램ㅇ](https://user-images.githubusercontent.com/96903384/204798441-3826e340-2419-43a1-8e21-69470f20df0d.PNG)
![강의평가 db](https://user-images.githubusercontent.com/96903384/204798479-f26056c6-b5b6-4220-bb1c-d462a3c39df9.PNG)

```javascript
module.exports.postLectureEvaluation = async (req, res) => {
  //className을 포함한 url처리하기
  const { q1, q2, q3 } = req.body;
  const { className } = req.params;
  const { id } = req.user;

  console.log(req.body);
  console.log(req.params);
  console.log(id);

  try {
    await Evaluation.create({
      q1,
      q2,
      q3,
      className,
      userId: id,
    });
    return res.redirect("/sClass");
  } catch (error) {
    console.log(error);
  }
};
```

## 프론트 진행상황
 -> 강의평가 데이터 송신
```html
         <div class="formBox">
          <label for="classTitle" id="titleLabel"
            >1. 강의에 얼마나 집중 했나요?</label
          ><br />
          <!-- 전체 영역 -->
          <div class="progress1">
            <!-- 프로그래스 바 -->
            <div class="state1"><span id="percentage1"></span></div>
          </div>

          <label for="classTime" id="timeLabel">
            2. 강의내용을 전반적으로 이해할 수 있었다.</label
          ><br />
          <!-- 전체 영역 -->
          <div class="progress2">
            <!-- 프로그래스 바 -->
            <div class="state2"><span id="percentage2"></span></div>
          </div>

          <label for="q3" id="departmentLabel">
            3. 강의에서 말하고싶은 점은?</label
          ><br />
          <input type="text" id="lectureInput" name="q3" />

          <button id="registrationBtn" onclick="prercentageFun()">
            제출하기
          </button>
        </div>
```

```javascript
function prercentageFun() {
  console.log("axios post active");
  let pathname = window.location.pathname;
  let className = pathname.split("/")[2];

  let q3Value = document.querySelector("#lectureInput").value;

  axios
    .post(`/lectureEvaluation/${className}`, {
      q1: percent1,
      q2: percent2,
      q3: q3Value,
    })
    .then((res) => {
      window.location.href = "/sClass";
      console.log(res);
    })
    .then((err) => console.log(err));
}
```

# 20221123 진행상황

## 프론트 진행상황
### 1. 학생 수업 등록전 수업 검색기능 구현

- 수업 검색전

![검색전](https://user-images.githubusercontent.com/63177849/203535340-130a382e-a80b-4a28-bff3-ac8f5772e921.jpg)

- 수업 검색후
![검색후](https://user-images.githubusercontent.com/63177849/203535401-bbd70f76-0b84-48f9-8f95-3f2e4b23c179.jpg)
-> 데이터베이스에 있는 수업명중에 검색input.value와 비교하여 똑같으면 데이터베이스에 수업명을 가져와서 버튼으로 등록

- 일치하는 수업 없을시
![수업없을시](https://user-images.githubusercontent.com/63177849/203551804-08407fc0-8146-48a7-806b-656e2a1016e4.jpg)

- 새로 생긴 버튼 클릭후 수업 등록 완료
![등록완료](https://user-images.githubusercontent.com/63177849/203535851-1e8d6ea3-596e-419a-b828-d7e6de72f7d4.jpg)

-> 원래는 검색창에 form으로 서버에 요청을 보내서 만들어둔 find모듈로 값을 가져오려 했으나 ejs를 render를 하면 창이 새로고침되서 새로운 방법이 필요하다 생각

-> form을 삭제하고 검색 버튼에 onclick이벤트를 달아서 axios HTTP통신을 통해서 find모듈에서 json데이터를 가져와 사용하는것으로 해결

### 2. 코드
```ejs
<div class="select-container">
  <div class="classBox">
    <div class="formBox">
      <h1 class="classSelectTitle">수업선택</h1>
      <label for="classSearch">수업명</label>
      <input type="text" id="classSearch" name="keyword" /><br />
      <br /><button type="submit" id="searchBtn" onclick="searchSubmit()">
        검색
      </button>
    </div>
  </div>
</div>
```
```javascript
async function searchSubmit() {
  console.log("axios active");

  await axios
    // await를 쓰지 않으면 통신속도때문에 검색버튼을 한번 눌러도 버튼이 달리지 않음
    // await써야지 통신 기다렸다가 한번에 달림
    .get("http://localhost:3000/class/find/?keyword")
    .then((res) => {
      const searchValue = searchInput.value;
      // const className = res.data[0].className; // 데베 수업 이름
      const classArr = res.data;
      const classNameArr = classArr.map((element) => {
        // 배열객체에서 className만 추출하여 배열로 만듬
        return element.className;
      });
      const realClassName = classNameArr.filter((element) => {
        // 추출한 className배열에서 inputValue와 일치하는 값만 걸러냄
        return searchValue == element;
      });

      if (realClassName[0] != undefined) {
        identifier = 1; // 식별자
        childBtn.innerText = realClassName[0]; // 새롭게 생성한 버튼 수업병으로
      } else {
        childBtn.remove(); // 일치 안하면 생성한 버튼 삭제
        br.remove();
        alert("수업이 없습니다.");
      }
    })
    .then((err) => {
      console.log(err);
    });

  if (identifier == 1) {
    // 식별자가 1(일치하는 수업명이 있으면)
    searchInput.insertAdjacentElement("afterend", childBtn); // 인풋창 뒤에 버튼 달고
    searchInput.insertAdjacentElement("afterend", br);
    identifier = 0; // 식별자 값 초기화
  }
}
```

## 백엔드 진행상황
### 1.등록한 클래스 삭제

- 백엔드 클래스 삭제 전
![image](https://user-images.githubusercontent.com/73984822/203531765-08771149-59ea-46eb-970a-b3110e8b6245.png)

![image](https://user-images.githubusercontent.com/73984822/203531833-98c95b33-2141-4ab1-9380-b49dff9057e6.png)

- 백엔드 클래스 삭제 후
![image](https://user-images.githubusercontent.com/73984822/203531911-48f0956a-6c37-42db-b59c-24cdc41a69f7.png)

![image](https://user-images.githubusercontent.com/73984822/203532027-cd3aa052-0fca-4e87-bc83-4bac01f88246.png)


```javascript
module.exports.delete = async (req, res) => {
  const { hiddenValue } = req.body;
  const { id } = req.user;
  const professor = await Professor.findOne({ where: { id } });
  try {
    if (professor) {
      await Class.destroy({ where: { className: hiddenValue } });
      return redirect("/pClass");
    }
  } catch (err) {
    console.log(err);
  }
};
```

## 머신러닝 진행상황

### 1. 저번주에 발생한 에러 해결

> 1. pb, pbtxt파일 생성관련 문제
> 2. pb파일 불러오기


### Error NO.1: pb파일 생성

pb파일을 생성하는 방법을 구글링으로 찾아봤을 때 model.save() 메소드를 사용해서 저장할 수 있다는 글을 보고 
생성했지만, 결론적으로 pb파일을 OpenCv에서 사용하려면 model.save() 메소드로 생성하면 안된다.

기존 TensorFlow1에서는 ```tf.train.write_graph()```메소드를 사용하여 pb, pbtxt파일을 생성했다.

```python
tf.train.write_graph(
    sess.graph_def,
    "./",
    "graph.pb",
    as_text=True #True는 pbtxt파일, False는 pb파일
)
```
하지만 위에코드에서 ```sess.graph_def```는 tensorflow1에서 ```tf.Session```이라는 객체를 사용해야하는데 Tensorflow2에서는 Session이 사라졌다.

그리고 TensorFlow1, 2 둘다 배포된 지 얼마 안된(1은 2015년 말 공개, 2는 2020년) 프래임워크라 정보가 많이 없었다.

OpenCv에서 pb파일을 사용하려면 Graph를 freezen을 해야한다.
TensorFlow2에서 그래프를 저장하는 방법은 아래의 코드를 사용하면 된다.

```python
import tensorflow as tf
from tensorflow import keras
from tensorflow.python.framework.convert_to_constants import convert_variables_to_constants_v2
import numpy as np

frozen_out_path = './models/1018F260c/'
frozen_graph_filename = 'graph'
model = keras.models.load_model('./models/1018F260c/1018F260c.h5')

full_model = tf.function(lambda x: model(x))
full_model = full_model.get_concrete_function(
    tf.TensorSpec(model.inputs[0].shape, model.inputs[0].dtype))

frozen_func = convert_variables_to_constants_v2(full_model)
frozen_func.graph.as_graph_def()

layers = [op.name for op in frozen_func.graph.get_operations()]
print("-" * 60)
print("Frozen model layers: ")
for layer in layers:
    print(layer)
print("-" * 60)
print("Frozen model inputs: ")
print(frozen_func.inputs)
print("Frozen model outputs: ")
print(frozen_func.outputs)

tf.io.write_graph(graph_or_graph_def=frozen_func.graph,
                  logdir=frozen_out_path,
                  name=f"{frozen_graph_filename}.pb",
                  as_text=False)

tf.io.write_graph(graph_or_graph_def=frozen_func.graph,
                  logdir=frozen_out_path,
                  name=f"{frozen_graph_filename}.pbtxt",
                  as_text=True)
```

### Error NO.2: pb 파일 불러오기

위에서 만든 pb파일을 불러오면 성공한다. 하지만 기존에 만들어놓은 코드에 맞지 않고 빠른 개발을 위해 방향을 수정했다.

원래 생각한 방식은 영상에서 pb파일에서 가져온 네트워크와 가중치를 이용하여 눈 부분을 인식하여 바로 예측을 하려했다.

현재 개발한 방식은 얼굴 전체를 인식하여 그 부분에서 눈 주변을 크롭한 후 그 이미지를 가지고 예측하는 방식을 사용했다.

얼굴을 인식하는 가중치,네트워크 파일은 기존 _**CreateData.py**_ 에서 사용한 _**models/deploy.prototxt**_(model파일), _**models/deploy.prototxt**_(config) 를 사용했다.

### 눈 깜빡임 인식 코드

```python
import sys
import cv2
import numpy as np
from keras.models import load_model

caffemodel_path = './CreateTrainingData/models/res10_300x300_ssd_iter_140000.caffemodel'
prototxt_path= './CreateTrainingData/models/deploy.prototxt'
model_path = './models/1018F2623/1018F2623.h5'
net = cv2.dnn.readNet(model=caffemodel_path, config=prototxt_path)

model = load_model(model_path)
if net.empty():
    print('Net is empty!')
    sys.exit(1)

cap = cv2.VideoCapture(0)
i = 0

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break

    h, w = frame.shape[:2]

    blob = cv2.dnn.blobFromImage(frame, scalefactor=1, size=(300, 300))
    net.setInput(blob)
    dets = net.forward()

    for i in range(dets.shape[2]):
        confidence = dets[0, 0, i, 2]
        if confidence < 0.5:
            continue

        x1 = int(dets[0, 0, i, 3] * w)
        y1 = int(dets[0, 0, i, 4] * h)
        x2 = int(dets[0, 0, i, 5] * w)
        y2 = int(dets[0, 0, i, 6] * h)

        face = frame[y1:y2, x1:x2]
        face = face/256

        if (x2 >= w or y2 >= h):
            continue
        if (x1<=0 or y1<=0):
            continue

        height_dist = (y2 - y1) // 2
        crop = frame[y1: y2 - height_dist, x1: x2]
        crop = cv2.cvtColor(crop, cv2.COLOR_BGR2GRAY)
        face_input = cv2.resize(crop, (192, 128))
        face_input = np.expand_dims(face_input, axis=0)
        face_input = np.array(face_input)

        modelpredict = model.predict(face_input)
        mask=modelpredict[0][0]
        nomask=modelpredict[0][1]

        on = modelpredict[0][0]
        off = modelpredict[0][1]

        if mask > nomask:
            color = (0, 255, 0)
            label = 'Eyes on %d%%' % (on * 100)
        else:
            color = (0, 0, 255)
            label = 'Eyes off %d%%' % (off * 100)

        cv2.rectangle(frame, pt1=(x1, y1), pt2=(x2, y2), thickness=2, color=color, lineType=cv2.LINE_AA)
        cv2.putText(frame, text=label, org=(x1, y1 - 10), fontFace=cv2.FONT_HERSHEY_SIMPLEX, fontScale=0.8,
                    color=color, thickness=2, lineType=cv2.LINE_AA)

    cv2.imshow('masktest', frame)

    key = cv2.waitKey(1)
    if key == 27:
        break

```

# 20221116 진행상황

## 백엔드 진행상황

### 1.프론트와 서버 연결
### 2.교수, 학생 로그인 분류
![학생로그인](https://user-images.githubusercontent.com/96903384/202244802-71d363a4-fd88-425b-bf12-ab6297756625.PNG)
![회원가입1](https://user-images.githubusercontent.com/96903384/202244870-174a9cdb-9e9f-4282-a4f6-409740a0e869.PNG)
![회원가입 교수](https://user-images.githubusercontent.com/96903384/202244943-3a9a70d8-c276-406a-bcfc-d09c5a7db099.PNG)
![회원가입 학생](https://user-images.githubusercontent.com/96903384/202244962-315a0a98-0c8d-40e3-962f-4fd843a66f09.PNG)

교수 로그인 진행

![교수로그인](https://user-images.githubusercontent.com/96903384/202153981-1054b80e-61bc-49ee-9533-a4f5432705c2.PNG)

![pclass수업페이지](https://user-images.githubusercontent.com/96903384/202154304-4455c0ae-5a7b-4247-ac19-13c4094303b5.PNG)

![교수님 수업등록 페이지;](https://user-images.githubusercontent.com/96903384/202154358-852bf9a4-2923-47a9-8c87-05838d80ef45.PNG)

학생 로그인 진행

![학생 로그인,,](https://user-images.githubusercontent.com/96903384/202154763-1741cf3b-9227-48d3-9bee-8bf1c9098329.PNG)

![학생 로그인 페이지](https://user-images.githubusercontent.com/96903384/202154956-ad3ce8cc-2c80-4090-aea2-1a249da458cd.PNG)

![sclass수업 선택](https://user-images.githubusercontent.com/96903384/202155034-0edcc926-66dd-4d91-ac61-8449d14a9c13.PNG)



``` javascript
const passport = require("passport");
const { Strategy: LocalStrategy } = require("passport-local");
const bcrypt = require("bcrypt");
const Student = require("../models/Student");
const Professor = require("../models/Professor");

module.exports = () => {
  passport.use(
    new LocalStrategy(
      {
        // 프론트에서 req.body에 넣어주는 정보. 객체 key 값을 정확히 적어줘야한다.
        usernameField: "id", // req.body = { userId: 'abcd', passport: 'xxx' }
        passwordField: "pw",
      },
      async (id, pw, done) => {
        try {
          const student = await Student.findOne({ where: { id } });
          if (!student) {
            // student에 유저가 있는지 확인 후 유저가 없다면
            const professor = await Professor.findOne({ where: { id } });
            if (!professor) {
              return done(null, false, {
                reason: "존재하지 않는 사용자입니다.",
              });
            }
            const result = await bcrypt.compare(pw, professor.pw);
            if (result) {
              -console.log("교수 로그인 입니다.");
              return done(null, professor);
            }
            return done(null, false, { reason: "비밀번호가 틀립니다." }); // 비밀번호 틀렸을 때
          }
          const result = await bcrypt.compare(pw, student.pw);
          if (result) {
            // 유저가 있다면 비밀번호 확인 후 done 두 번째 인자로 유저 정보 넘김
            console.log("학생 로그인입니다.");
            return done(null, student);
          }
          return done(null, false, { reason: "비밀번호가 틀립니다." }); // 비밀번호 틀렸을 때
        } catch (e) {
          console.error(e);
          return done(e); // 서버 에러가 있는 경우 done 첫 번째 인자로 error 정보 넘김
        }
      }
    )
  );
};

```
usercontroller
``` javascrip

    return req.login(user, async (loginErr) => {
      const id = user.id;
      // req.login() 요청으로 passport.serializeUser() 실행
      if (loginErr) {
        return next(loginErr);
      } else if (!loginErr) {
        try {
          const student = await Student.findOne({ where: { id } });
          if (student) {
            return res.redirect("/sClass");
          } else {
            return res.redirect("/pCalss");
          }
        } catch (error) {
          console.log(error);
        }
      }
    });
  })(req, res, next);
```

## 딥러닝 진행상황

학습된 모델을 opencv에서 불러오려면 cv2.dnn.readNet()메소드를 사용하는데 이메소드의 인자로 훈련된 가중치와 네트워크를 담고있는 파일을 넣어줘야한다.
 
![스크린샷 2022-11-16 오후 10 35 37](https://user-images.githubusercontent.com/63188145/202194673-7a9feb6a-cb61-44f4-8979-a30772f3cccf.png)

이때 .pb파일과 .pbtxt파일을 생성한 후 불러와야하는데 아래와 같은 문제를 직면했다.

1. pbtxt파일 생성 불가
> 1번 문제는 현재 사용하고 있는 Tensorflow2에서 pbtxt파일을 생성할 수 없는 상태이다. 아래의 코드는 Tensorflow1에서만 사용할 수 있는 메소드
``` python
tf.train.write_graph(
    graph_or_graph_def,
    logdir,
    name,
    as_text=True
)
```

2. pb파일 불러오기 실패
> saved_model.pb파일은 불러왔을 때 아래와 같은 오류가 뜬다

```
[libprotobuf ERROR /Users/xperience/actions-runner/_work/opencv-python/opencv-python/opencv/3rdparty/protobuf/src/google/protobuf/wire_format_lite.cc:581] String field 'opencv_tensorflow.FunctionDef.Node.ret' contains invalid UTF-8 data when parsing a protocol buffer. Use the 'bytes' type if you intend to send raw bytes. 
Traceback (most recent call last):
  File "/Users/admin/Desktop/Project/VideoProcessingBasedLectureEvaluation/MachineLearning/BlinkingRecognition.py", line 7, in <module>
    net = cv2.dnn.readNet(model_path, framework='tensorflow')
cv2.error: OpenCV(4.6.0) /Users/xperience/actions-runner/_work/opencv-python/opencv-python/opencv/modules/dnn/src/tensorflow/tf_io.cpp:42: error: (-2:Unspecified error) FAILED: ReadProtoFromBinaryFile(param_file, param). Failed to parse GraphDef file: ./models/1018F260c/saved_model.pb in function 'ReadTFNetParamsFromBinaryFileOrDie'


```

검색결과 .pb파일에 문제가 있을 수 있다는 결론을 얻을 수 있었다.

3. cv2.dnn.readNet()메소드에 .h5파일을 넣어본다.
> 위의 방법을 사용했을 때 파일을 읽어오는게 가능했다. 하지만 .h5 넣었을 때 어떻게 사용해야하는지 잘 모르겠다.
기존에 사용하던 .pb, .pbtxt(.caffemodel, prototxt)파일을 인수로 넣어서 사용하는 방법을 쓰면 에러가 난다.


# 221108 회의 내용 및 진행상황

## - 프론트 진행상황

### 1. 수업 집중도 데이터 페이지 구현

![데이터페이지](https://user-images.githubusercontent.com/63177849/200557731-9ce832ae-0c81-4b01-b793-4b57cf87ead3.png)

-> 실제 수업의 집중도와 학생이 강의평가에서 평가한 집중도 데이터를 수치화해 그래프로 표현

### 2. 수업 집중도 데이터 페이지 핵심 코드

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/2.7.2/Chart.min.js"></script>
<canvas id="canvas" style="display: inline-block; width: 450px; height: 350px; position: relative; right: 45px;"></canvas
          ><br />
          <div class="labelBoxStick">
            <label for="realDataStick" id="realDataStick">실제 집중도</label>
            <br />
            <label for="lectureDataStick" id="lectureDataStick"
              >강의평가 집중도</label
            ><br />
          </div>
          <div class="progress-bar-real">
            <div class="progressReal"></div>
          </div>
          <div class="progress-bar-lecture">
            <div class="progressLecture"></div>
          </div>
```

``` javascript
// chart
new Chart(document.getElementById("canvas"), {
  type: "line",
  data: {
    labels: ["1", "2", "3", "4", "5", "6", "7"],
    datasets: [
      {
        label: "수업 집중도",
        data: [10, 3, 30, 23, 10, 5, 50],
        borderColor: "rgba(255, 201, 14, 1)",
        fill: true,
        lineTension: 0, // 직선을 그리려면 0
      },
      {
        label: "강의평가 집중도",
        data: [1, 3, 15, 10, 25, 30, 5],
        borderColor: "skyblue",
        fill: true,
        lineTension: 0,
      },
    ],
  },
  options: {
    responsive: false, // false면 차트 크기 조정 가능
    title: {
      display: true,
      text: "수업 + 강의평가 집중도",
    },
    tooltips: {
      // 그래프에 마우스 대면 데이터 텍스트로 보여주는 툴팁
      mode: "index", // 동일한 인데스인 항목을 찾습니다.
      intersect: false, // 툴팁 모드는 마우스 위치가 요소를 교차할 때만 적용
    },
    hover: {
      mode: "nearest", // 점과 가장 가까운 거리에 있는 항목들을 가져옵니다.
      intersect: true,
    },
    scales: {
      xAxes: [
        {
          // x축
          display: true,
          scaleLabel: {
            display: true,
            labelString: "hour",
          },
        },
      ],
      yAxes: [
        {
          // y축
          display: true,
          ticks: {
            suggestedMin: 0,
          },
          scaleLabel: {
            display: true,
            labelString: "concentration",
          },
        },
      ],
    },
  },
});

// 막대 그래프
const progressReal = document.querySelector(".progressReal");
const progressLecture = document.querySelector(".progressLecture");

let realData = 80;
let lectureData = 20;

progressReal.style.width = realData;
progressReal.innerHTML = `<span>${realData}%</span>`;

progressLecture.style.width = realData;
progressLecture.innerHTML = `<span>${lectureData}%</span>`;

```

### 3. 향후 계획
-> 백엔드와 연계하는 작업을 주로 할 예정이고 웹페이지가 완성되면 수집한 데이터로 테스트 시험해 볼 예정

## 백엔드 진행 상황
1.passport 로그인 구현
2. 강의 평가  DB테이블 구축

``` javascript
const passport = require("passport");
const { Strategy: LocalStrategy } = require("passport-local");

const bcrypt = require("bcrypt");

const Student = require("../models/Student");

const passportConfig = { usernameField: "id", passwordField: "pw" };

const passportVerify = async (id, pw, done) => {
  try {
    const user = await Student.findOne({ where: { id } });
    if (!user) {
      done(null, false, { message: "존재하지 않는 사용자 입니다." });
      return;
    }

    const compareResult = await bcrypt.compare(pw, user.pw);

    if (compareResult) {
      done(null, user);
      return;
    }

    done(null, false, { reason: "올바르지 않은 비밀번호 입니다." });
  } catch (error) {
    console.error(error);
    done(error);
  }
};

module.exports = () => {
  passport.use("local", new LocalStrategy(passportConfig, passportVerify));
};
```

``` javascript
module.exports.login = async (req, res) => {
  try {
    // 아까 local로 등록한 인증과정 실행
    passport.authenticate("local", (passportError, user, info) => {
      // 인증이 실패했거나 유저 데이터가 없다면 에러 발생
      if (passportError || !user) {
        res.status(400).json({ message: info });
        return;
      }
      // user데이터를 통해 로그인 진행
      req.login(user, { session: false }, (loginError) => {
        if (loginError) {
          res.send(loginError);
          return;
        }
        // 클라이언트에게 JWT생성 후 반환
        const token = jwt.sign(
          { id: user.id, name: user.name, auth: user.auth },
          process.env.ACCESS_SECRET,
          { expiresIn: "1m", issuer: "jungseok" }
        );
        const refresh = jwt.sign(
          {
            id: user.id,
            name: user.name,
            auth: user.auth,
          },
          process.env.REFRESH_SECRET,
          { expiresIn: "10m", issuer: "jungseok" }
        );
        console.log("token: ", token);
        console.log("refresh:", refresh);
        res.redirect("/main");
      });
    })(req, res);
  } catch (error) {
    console.error(error);
    next(error);
  }
};
```
![로그인](https://user-images.githubusercontent.com/96903384/200614480-9e2f05cb-d54a-4488-819e-0ff1854be078.PNG)

![토큰](https://user-images.githubusercontent.com/96903384/200614575-53bfa15f-746f-4484-9965-7dc4011cd74c.PNG)

![로그인 오류](https://user-images.githubusercontent.com/96903384/200614516-c2ae02d4-8c96-4d6b-a2d3-702e0d5d5eb3.PNG)

2.강의평가 DB구축
``` javascript
const Sequelize = require("sequelize");
//
module.exports = class User extends Sequelize.Model {
  static init(sequelize) {
    return super.init(
      {
        q1: {
          type: Sequelize.INTEGER(20),
          allowNull: false,
        },
        q2: {
          type: Sequelize.INTEGER(20),
          allowNull: false,
        },
        q3: {
          type: Sequelize.INTEGER(20),
          allowNull: false,
        },
        q4: {
          type: Sequelize.INTEGER(20),
          allowNull: false,
        },
        q5: {
          type: Sequelize.INTEGER(20),
          allowNull: false,
        },
        q6: {
          type: Sequelize.STRING(255),
          allowNull: false,
        },
      },
      {
        sequelize,
        timestamps: false,
        underscored: false,
        modelName: "Evaluation", // 모델 이름을 설정, 노드 프로젝트에서 사용
        tableName: "Evaluation",
        paranoid: false,
        charset: "utf8", //한글을 입력하기 위한 설정
        collate: "utf8_general_ci", //한글을 입력하기 위한 설정
      }
    );
  }

  static associate(db) {
    db.Evaluation.belongsTo(db.Class, {
      foreignKey: "CevaluationId",
      sourceKey: "id",
    });
  }
};
```
![강의평가 질문 디비](https://user-images.githubusercontent.com/96903384/200617177-9869db0e-0e21-4799-80e9-d5392b32b14c.PNG)

## 머신러닝 진행상황

저번주에는 약 3000개의 데이터를 가지고 학습하여 아래와 같은 결과를 얻을 수 있었다.

![199227222-31b9f47e-a5e4-4cf0-a36b-fbb897dad66a](https://user-images.githubusercontent.com/63188145/200745406-c92bc79a-240d-4639-8bd3-d474983e97cb.png)

이번주에는 약 4000개의 데이터를 학습하여 아래와 같은 결과가 나왔다.

<img width="320" alt="스크린샷 2022-11-09 오후 2 05 59" src="https://user-images.githubusercontent.com/63188145/200745573-19643455-f169-41d6-806e-149cc33767f5.png">

![스크린샷 2022-11-08 오후 11 07 14](https://user-images.githubusercontent.com/63188145/200745586-b5c88870-5b27-45ad-bef1-4278223b8e0e.png)

# 201101 회의 내용 및 진행상황

## branch 구성

![1](https://user-images.githubusercontent.com/96903384/199461810-a79dc67b-5bf8-42fe-965c-48553b27a237.PNG)
![7](https://user-images.githubusercontent.com/96903384/199461833-2f3b8b75-a078-487a-b71a-06204cdff952.PNG)
![2](https://user-images.githubusercontent.com/96903384/199461846-e66c1908-388b-4e82-87cf-f186e7db8797.PNG)
![3](https://user-images.githubusercontent.com/96903384/199461853-e4b2d5c3-7961-4797-9fb9-d6f79082e6f6.PNG)
![4](https://user-images.githubusercontent.com/96903384/199461863-4e1a5e02-413c-49b9-a6e8-bc9541344276.PNG)
![5](https://user-images.githubusercontent.com/96903384/199461869-d833be8f-139a-4449-a37b-99a784d8d49d.PNG)
![6](https://user-images.githubusercontent.com/96903384/199461883-96890013-7af8-455f-883e-9a096f2ac173.PNG)

**main branch** :  프로젝트가 완성되었을 때 최종적으로 병합하기 위한 브랜치<br/>
**jaeyoun miji hyemi yeseong jungseok branch**: 각자 이름으로 브랜치를 구성하여 각자 자신이 만든 파트별 작업을 진행하는 브랜치<br/>
**back branch** : backend 기능 구현이 모두 완료 되었을 때 병합을 위한 브랜치

**최근 브랜치 이동경로**<br/>
<img width="893" alt="KakaoTalk_20221102_154446638" src="https://user-images.githubusercontent.com/96903384/199462496-cef36973-e941-4d98-ac8b-cf9b03c513bb.png">


## - 백엔드 진행상황
    1. class 등록 api 생성
    2. 검색 기능 구현 완료
    3. token의 유효성을 검사하는 middleware 생성


1.class 등록
```javascript
const { className, professor, department, classTime, place, people } = req.body;
  
    try {
      await Class.create({
        className,
        professor,
        department,
        classTime,
        place,
        people,
      });
      return res.json({className, professor, department, classTime, place, people}).redirect("/")
    } catch (err) {
      console.log(err);};
```
![image](https://user-images.githubusercontent.com/73984822/199511641-65b2ee87-bf8a-473c-bf74-d831b13efd52.png)

![image](https://user-images.githubusercontent.com/73984822/199511795-5ab683f1-7f7a-404f-bcfb-dc9600f5307f.png)


2. 검색 기능
```javascript
module.exports.find = async (req, res) => {
  const { keyword } = req.query;
  try {
    const item = await Class.findAll({
      where: {
        [Op.or]: [
          {
            className: {
              [Op.like]: `%${keyword}%`,
            },
          },
          {
            professor: {
              [Op.like]: `%${keyword}%`,
            },
          },
        ],
      },
    });
    if (item.length === 0) {
      return res.status(401).json({ message: "일치하는 수업이 없습니다!" });
    }
    return res.json({ item });
  } catch (err) {
   ; console.log(err)
  }
};
```
![image](https://user-images.githubusercontent.com/73984822/199520306-588e52b7-e81e-4af4-8ed9-a4c0d2649a7d.png)

3.token의 유효성을 검사하는 middleware
```javascript
if(req.headers.authorization){
        //Request의 header의 Authorization에서 토큰을 추출
        let header = req.headers["authorization"]
        
        //Authorization에서 'Bearer'가 포함되어 있으므로 split 사용!!
        let token = header && header.split("")[1]
        
        //유효성검사
        jwt.verify(token, process.env.ACCESS_SECRET, (err,user)=>{
            if(err) {
                res.status(404).json(err)
            }else{
                req.user = user;
                next();
            }
    })
    }else{
        res.status(401).json({error: "Auth Error"})
    }

```
```javascript
   //class를 등록할때 token의 유효성을 검사할수 있도록 middleware 설정하기
   classRouter.route("/register").all(authToken).post(classes.register)

```
->accessToken이 만료되었을때 재발행하는 코드 필요!

## - 프론트 진행상황

### 1. 프로트 페이지 구조도

![](https://user-images.githubusercontent.com/63177849/199226181-8f136c6c-04a5-4f4c-b503-c71f0fbd2025.jpg)

### 2. 백엔드와 연결하여 로그인 및 회원가입 구현

-> 로컬서버에서 사용가능 회원가입시 로컬 DB에 회원정보가 저장되고 수업 목록 페이지가 뜸

### 3. 강의평가 페이지 제작

![강의평가페이지](https://user-images.githubusercontent.com/63177849/199224939-03da391a-5d4a-4793-9c1b-6b745742bc8c.jpg)
1. html
```html
    <!-- 수업 등록 -->
    <div class="registration-container">
      <div class="classBox">
        <h1 class="title">강의평가</h1>
        <div class="formBox">
          <!-- <form method="POST"> -->
          <label for="classTitle" id="titleLabel"
            >1. 강의에 얼마나 집중 했나요?</label
          ><br />
          <!-- 전체 영역 -->
          <div class="progress1">
            <!-- 프로그래스 바 -->
            <div class="state1"><span id="percentage1"></span></div>
          </div>

          
          <label for="classTime" id="timeLabel">
            2. 강의에서 얻을 수 있는 점이 있었나요?</label
          ><br />
          <!-- 전체 영역 -->
          <div class="progress2">
            <!-- 프로그래스 바 -->
            <div class="state2"><span id="percentage2"></span></div>
          </div>

          <label for="department" id="departmentLabel">
            3. 강의가 만족스러웠나요?</label
          ><br />
          <!-- 전체 영역 -->
          <div class="progress3">
            <!-- 프로그래스 바 -->
            <div class="state3"><span id="percentage3"></span></div>
          </div>

          <button id="registrationBtn">제출하기</button>
          <!-- </form> -->
        </div>
      </div>
    </div>
```
2. css
```css
/* 프로그래스 바 */
.progress1, .progress2, .progress3 {
  width: 75%;
  height: 50px;
  position: relative;
  top: 0;
  left: 0;
  overflow-x: hidden;
  cursor: pointer;
  border: 1px solid black;
  margin: 0 auto;
  border-radius: 2px;
}

.state1, .state2, .state3 {
  width: 0;
  height: 50px;
  position: absolute;
  top: 0;
  left: 0;
  background-color: #448593;
}

#percentage1, #percentage2, #percentage3 {
  line-height: 50px;
  vertical-align: middle;
}
```
3. javascript
```javascript
$(document).ready(function () {
  //프로그래스 바를 클릭
  $(".progress1").click(function (e) {
    // 변수 x는 .progress의 left값에서 클릭한 위치의 X값을 뺀다.
    // e.pageX는 화면에서 클릭한 X의 위치를 가져온다.
    var x = e.pageX - $(".progress1").offset().left;
    //변수 clickPercentage는 변수 x / .progress.너비
    clickPercentage = x / $(".progress1").width();
    //.state의 너비는 (.progress의 너비에서 변수 clickPercentage를 곱한 값);
    $(".state1").width($(".progress1").width() * clickPercentage);
    var percentage = clickPercentage * 100;
    //Math.floor() 소수점 버림, 정수를 반환하는 함수
    $("#percentage1").text(Math.floor(percentage));
  });
});
```

## - 머신러닝 파트 진행상황

### Learning Early Stopping

![스크린샷 2022-11-01 오후 8 16 23](https://user-images.githubusercontent.com/63188145/199221429-0c473770-3977-4f47-b279-3e50cab3fda7.png)

학습을 진행할 때 너무 많은 epoch는 overfitting을 일으키고 너무 적은 epoch는 underfitting을 일으키는데, 이러한 문제를 해결하기 위해 Early Stopping을 사용한다.

![스크린샷 2022-11-01 오후 8 17 45](https://user-images.githubusercontent.com/63188145/199221484-cff04c93-eca7-4f23-9fcb-d15bbaf18f20.png)

``` python

early_stopping_calback = EarlyStopping(monitor='loss', patience=10)
checkpointer = ModelCheckpoint(filepath=modelpath, monitor='loss', verbose=0, save_best_only=True)

hist = model.fit(X_train, Y_train, batch_size=64, epochs=200, callbacks=[early_stopping_calback, checkpointer])

```

patience=10

![스크린샷 2022-11-01 오후 8 34 27](https://user-images.githubusercontent.com/63188145/199227150-f0c8939d-2d2d-4bee-a367-d2add3ccd8ca.png)
![스크린샷 2022-11-01 오후 8 34 39](https://user-images.githubusercontent.com/63188145/199227158-12946426-1cd8-4f57-bd97-cc59e113a035.png)

patience=5
![스크린샷 2022-11-01 오후 8 48 20](https://user-images.githubusercontent.com/63188145/199227167-e369a34e-e296-4207-a1c9-0dfc2a8bff4c.png)
![스크린샷 2022-11-01 오후 8 48 43](https://user-images.githubusercontent.com/63188145/199227172-82fb14e7-d7e2-4355-a464-8e30f570af38.png)

patience=3
![스크린샷 2022-11-01 오후 8 51 00](https://user-images.githubusercontent.com/63188145/199227182-896f3921-18b4-478d-870d-cefeb1c71eb7.png)
![스크린샷 2022-11-01 오후 8 51 12](https://user-images.githubusercontent.com/63188145/199227195-78ad85a8-1ba6-46c7-a1be-782aa523cc4d.png)

patience=1
![스크린샷 2022-11-01 오후 8 53 55](https://user-images.githubusercontent.com/63188145/199227202-56683fe5-f044-4457-ba32-d00599c46d75.png)
![스크린샷 2022-11-01 오후 8 54 04](https://user-images.githubusercontent.com/63188145/199227222-31b9f47e-a5e4-4cf0-a36b-fbb897dad66a.png)

### 모델 평가

학습된 모델을 평가하는 방법은 여러 방법이 있다.

<img width="772" alt="스크린샷 2022-11-01 오후 7 51 39" src="https://user-images.githubusercontent.com/63188145/199217308-e8d73fc3-8ce3-41a7-9335-e850106d8d03.png">

* **정확도(Accuracy)**

전체 데이터 중에 정확하게 예측한 데이터의 수

ACC = TP + TN / TP + TN + FP + FN

* **Log Loss**

실제 답안에 해당하는 확률 값을 음의 로그를 취한 후 모두 더한 값의 평균

100%의 확률(확신)로 답을 구한 경우 log loss는 -log(1.0) = 0, 80% 확률의 경우에는 -log(0.8) = 0.22314, 60% 확률의 경우에는 -log(0.6) = 0.51082
이 값들의 평균

* **정밀도(Precison)**

양성으로 판단한 것 중 진짜 양성 비율

PREC = TP / TP + FP

* **재현율(ReCall)**

진짜 양성인 것들 중에서 올바르게 양성으로 판단한 비율

ReCall = TP / TP + FN

* **F1 Score**

F1 Score는 정밀도와 재현율을 결합하여 만든 지표이다. 정밀도와 재현율의 조화평균

F1 Score = 2 * Prec * Recall/(Price + Recall)

``` Python

print('Test accuracy:', accuracy_score(Y_test, Y_pred))
print('Test loss:', log_loss(Y_test, y_predicted))
print("F1-score: {:.2%}".format(f1_score(Y_test, Y_pred, average='macro')))

```

결과 화면

![스크린샷 2022-11-01 오후 8 16 48](https://user-images.githubusercontent.com/63188145/199221347-37d76311-83e5-41b2-a575-c0af336163d6.png)

***


# 221026 회의 내용 및 진행상황


- 프론트 진행 사항
    1. 학생 수업 등록 페이지 작업 완료 (교수와 학생 수업 등록 페이지 구분)

![학생 수업 등록 페이지](https://user-images.githubusercontent.com/63177849/198056587-0d45180a-5423-4d0f-93bf-52fe4cc56025.jpg)

![학생 수업 등록 페이지2](https://user-images.githubusercontent.com/63177849/198056604-a085b3c0-aa02-4ac7-96b3-aa7aeb20a713.jpg)

![수업 등록 페이지3](https://user-images.githubusercontent.com/63177849/198056624-ca9732e9-9d49-4ebd-ba96-3ba2744c0f40.jpg)

* 프론드 핵심 코드 리뷰

![학생 수업 등록 페이지3](https://user-images.githubusercontent.com/63177849/198056914-bac9bf14-5896-4170-9a74-4877f36c0db5.jpg)

-> 평소에는 숨겨져 있는 수업 등록 UI를 +버튼을 클릭하면 나타나고 수업을 선택하고 등록 완료 버튼을 클리하면 수업 목록에 새로운 엘리먼트로 버튼이 추가되는 구조입니다.

***

# 221012 회의 내용 및 진행상황

## 진행 상황
* **프로젝트 수정**<br/> 
    눈 깜박임과 환경변수를 통한 집중도 테스트 -> **눈 깜박임과 지역변수를 통하여 강의 평가의 정확성 측정 할 
    수 있는 강의 평가 사이트 제작**
* **변경 이유**<br/>
    프로젝트를 진행함에 있어서 확실한 목적성이 없어 프로젝트가 유동적으로 변하고 그에 따라 UI가 계속적으로 
    변해, 확실한 목적성이 있는 프로젝트로 변경

## 프로젝트 UI
<초기 페이지><br/>
![로그인 페이지2](https://user-images.githubusercontent.com/96903384/195367662-6ecba8f4-d8af-475e-9ba1-84ed3927ec67.PNG)

<회원가입 페이지><br/>
 _교수 회원가입과 학생 회원가입 분류_<br/>
![화원가입2](https://user-images.githubusercontent.com/96903384/195367731-064a8ef3-41fe-4a04-878e-6b3ab54ad94a.PNG)

<학생 페이지><br/>
![기본페이지2](https://user-images.githubusercontent.com/96903384/195368202-1b6a14d1-0f1d-433f-9dd4-6da253e2c380.PNG)

![수업등록후 페이지](https://user-images.githubusercontent.com/96903384/195368447-6d8b2c82-f685-4d67-8524-2657d3b186e8.PNG)

![강의평가2](https://user-images.githubusercontent.com/96903384/195368868-72ce1a5c-57ef-4462-94d7-215cf1a717bc.PNG)

<교수 페이지><br/>

![2222](https://user-images.githubusercontent.com/96903384/195379412-65db6a95-940b-4c50-9333-af44e5180242.PNG)

![수업등록후 페이지](https://user-images.githubusercontent.com/96903384/195368447-6d8b2c82-f685-4d67-8524-2657d3b186e8.PNG)

![수업등록](https://user-images.githubusercontent.com/96903384/195369371-3a05ec26-3aeb-47ed-aa86-c3e5d1e4f0b6.PNG)

![그래프2](https://user-images.githubusercontent.com/96903384/195369401-9be03562-641c-4661-8105-f218d7975358.PNG)

- 백엔드 진행 상황
    1. 프로젝트 수정에 따른 user DB모델 수정
    2. Routers 생성 및 모듈화를 위해 Controllers에 콜백 함수 작성

![controllers](https://user-images.githubusercontent.com/96903384/195380765-cba0df9e-3cf0-4041-90b0-863e0b1c438d.PNG)

- 프론트 진행 상황
    1. 로그인 페이지 작업
    2. 작업하며 새로운 레이아웃 수정 진행중

![캡스톤 로그인 페이지](https://user-images.githubusercontent.com/63177849/195348891-c0d3d307-bc2b-4368-960e-88599ec9cdd6.jpg)

***

# 221005 회의 내용 및 진행상황

## 교수님의 피드백

## 회의 내용



## 진행 상황

- 백엔드 진행 상황
    1. 서버 구축(node.js 의 express)
    2. mysql db 연동 및 model 구조화 작업
        * user model
        * class model
- 프론트 진행 상황
    1. 메인페이지 html, css 작업
    2. 작업하며 레이아웃 수정

![캡스톤1](https://user-images.githubusercontent.com/63177849/194087797-2b30c44d-7e1a-4382-87ef-ccb634925878.png)
![캡스톤2](https://user-images.githubusercontent.com/63177849/194087816-481fe86f-8a1b-45c0-bec5-cd89c1d01078.png)

***

# 220928 회의 내용 및 진행상황

## 회의 내용
 이번 주는 페이지 레이아웃을 같이 디자인했다.
앞으로는 아직 미완성인 페이지 레이아웃을 다듬고 얼굴인식이 되어 나온 사진 파일들을 라벨링 하여 프로그램에 학습 시킬 계획이다.

## 진행 상황
 처음에는 로그인 기능을 학생들(회원)과 관리자(교수 or 선생)으로 구상하였으나 수업 집중도를 데이터로 보여주는데 굳이 로그인 시스템을 두 가지로 나눌 필요가 없다고 판단하여 로그인은 관리자만 가능하도록 변경하고 관리자는 수업을 등록하는 기능과 자신의 수업 들을 관리할 수 있는 기능으로 편성했다.

<img width="217" alt="스크린샷 2022-09-29 오전 9 09 02" src="https://user-images.githubusercontent.com/63188145/192909925-c87a6e31-4751-403f-9260-affb81dc4e6c.png">

 지난주에 마스크, 모자 등으로 얼굴이 가려지면 인식이 안되었던 문제를 해결하여 이제 마스크 모자등으로 얼굴이 가려져도 얼굴인식에 문제가 없다.

***

# 220915 회의 내용 및 진행상황

## 회의 내용

1. 각자 아이디어를 하나씩 가져오기로 해서 아이디어 회의 후 가장 인기가 좋았던
아이디어인 "인공지능을 이용한 눈 깜빡임 횟수를 통해 집중도를 검출하는 프로젝트" 선정

2. 카메라로 사람의 눈 깜박임 횟수나 눈을 감고 있는 시간등을 측정하여
수업 or 강의의 집중도를 웹에 데이터로 표시하는 프로젝트

## 진행 상황

데이터 수집 -> 전처리 -> 라벨링 -> 학습 순서로 진행 예정

먼저 눈 깜빡임을 학습시키기 위해 눈을 뜬 사진과 눈을 감고있는 사진을 각각 학습시켜야 한다.

데이터 전처리를 위해 Open Cv를 이용하여 사진 or 영상에서 얼굴을 인식하여 얼굴 부분을 크롭해서 저장해야한다.

1주차에 사용한 코드에서는 haarcascade를 사용했는데 마스크를 쓰고 있으면 얼굴로 인식하지 않는 문제가 발생한다.

***