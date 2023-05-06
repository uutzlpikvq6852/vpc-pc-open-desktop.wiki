# 1.1
## Proxy

```mermaid
stateDiagram
  [*] --> IPProtocolInclude
  IPProtocolInclude --> Hosts
  Hosts --> [*]: Y
  Hosts --> DomainHandles: N
  DomainHandles --> DefaultNameServer: N
  DomainHandles --> RuleNameServer: Y
  RuleNameServer  --> Proxy
  DefaultNameServer --> IPHandles
  IPHandles --> RuleNameServer: Y
  IPHandles --> [*]: N
  Proxy --> [*]
```


# 1.0
## Default

```mermaid
stateDiagram
  [*] --> IPProtocolInclude
  IPProtocolInclude --> DefaultNameServer
  DefaultNameServer --> [*]
```

## Proxy

```mermaid
stateDiagram
  [*] --> IPProtocolInclude
  IPProtocolInclude --> DomainHandles
  DomainHandles --> DefaultNameServer: N
  DomainHandles --> RuleNameServer: Y
  RuleNameServer  --> Proxy
  DefaultNameServer --> IPHandles
  IPHandles --> RuleNameServer: Y
  IPHandles --> [*]: N
  Proxy --> [*]
```
