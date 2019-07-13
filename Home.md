## Welcome to the testuml wiki!


```plantuml
@startuml
start
:解析上游消息;
:存储消息数据;
if (存储失败) then 
    note right
        记录日志
    end note
    stop
endif
:投递下游消息;
@enduml
```