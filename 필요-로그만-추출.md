```
fluentd.yaml file에서

"  system.input.conf: |- " 이 부분이 log 가져오는 부분입니다.

여기서 특정 로그만 가져오고 싶으면 # 으로 주석처리하거나,
tag 라고 적혀 있는 것을 보게 됩니다.
(Ex. tag salt)

tag name을 복사하여 아래쪽에
"  output.conf: |- "
    <match **>

(match ** -> 설정한 모든 로그를 가져오겠다.)

**을 tag 명으로 바꾸면 특정 로그만 가져 올 수 있습니다.
(Ex. match salt)
```