```plantuml
@startuml
entity Reserve
entity Inquiry
entity Agent
entity Property

Reserve *--1 Inquiry
Inquiry 1--1 Agent
Agent 1--* Property
@enduml