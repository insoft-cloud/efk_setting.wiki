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

```
원하는 로그가 Examlple 없으면 아래와 같이 만들어서
    # Example:
    <source>
      @id syslog
      @type tail
      format syslog
      path /var/log/syslog
      pos_file /var/log/syslog.pos
      tag syslog
    </source>
```

```
Kibana에서 특정 Log보기
Kibana 접속하여 Management-Index Patterns-Create index pattern 을 클릭 후 
index-name을 "logstash-"입력 후 Next를 클릭 후
Time Filter field name을 "@timestamp" 선택 후 Create index pattern을 클릭합니다.

Discover로 가시면 로그 정보를 확인 할 수 있는데, 특정 로그만 보고 싶을 때는
Available fields 목록에서 원하는 항목에 마우스를 가져가면 add 라는 항목이 생기는데, 클릭하시면 됩니다.
(Ex. 호스트 별로 MESSAGE를 보고 싶을 때 - "_HOSTNAME" add, "MESSAGE" add 클릭하면 호스트별로 MESSAGE 볼수 있습니다.)
```

