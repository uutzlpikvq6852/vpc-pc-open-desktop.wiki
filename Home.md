# 白名单
> 程序只會向以下地址請求數據。 如發現其它地址，立刻卸載殺毒。
## 基礎資源
+ https://cdn.jsdelivr.net/gh/uutzlpikvq6852/vpc-pc-open-desktop@release
+ https://raw.githubusercontent.com/uutzlpikvq6852/vpc-pc-open-desktop/release
## generate_204
+ http://dnet.mb.qq.com/rsp204
+ http://dxp.baidu.com
+ http://www.google.com/generate_204
+ http://www.youtube.com/generate_204
+ http://github.com/generate_204
+ http://telegram.org/generate_204
## 連通性
+ http://edge-http.microsoft.com/captiveportal/generate_204
+ http://connectivitycheck.gstatic.com/generate_204
+ http://dnet.mb.qq.com/rsp204
+ http://www.google-analytics.com/generate_204
+ http://www.google.com/generate_204
+ http://cp.cloudflare.com/generate_204

## 默認DNS
+ https://223.6.6.6/dns-query
+ https://223.5.5.5/dns-query
+ https://1.12.12.12/dns-query
+ https://120.53.53.53/dns-query
+ https://8.8.4.4/dns-query
+ https://8.8.8.8/dns-query
+ https://1.0.0.1/dns-query
+ https://1.1.1.1/dns-query

# UA
```javaScript
vpc ${version}
vpc 1.0.0-beta.5
```

# 概覽
![image](https://user-images.githubusercontent.com/114529951/235689689-83df5fca-c18a-4ba3-8ca7-f27338996611.png)

## 頂部欄
![image](https://user-images.githubusercontent.com/114529951/235690186-b4dc6f7b-02cd-4d0a-8f26-7ec0ef284e13.png)

+ A 網絡是否在線（綠色=在線）（紅色=離線）
+ B 設置
+ C 是否開啟動畫
+ D 國際化
+ E 最小化
+ F 關閉

## 網絡延遲
![image](https://user-images.githubusercontent.com/114529951/235690727-d39abcdc-64bd-4387-afc4-4539283c6e3b.png)

+ A 代理前延遲
+ B 代理後延遲
+ C 重新測速
+ D 超時
+ E 高延遲
+ F 測速緊

# 配置
## 網關
![image](https://user-images.githubusercontent.com/114529951/236127096-1a836481-bb24-4971-8f6b-82a0b8b29071.png)

+ A 系統代理 可選
+ B 虛擬網卡 可選
+ C HTTP 必選
+ D SOCK5\SOCK4 必選

## 内核
![image](https://user-images.githubusercontent.com/114529951/236127866-390f6198-a065-4ba3-a14b-0384a79d8419.png)
> 不同核心有不同適配嘅規則。 唔兼容嘅語法會自動過濾，後期會新增Meta同V2Ray嘅語法。
+ A Clash Premium 正在開發
+ B Clash Meta 等待開發
+ C V2Ray Core 等待開發

## 節點
![image](https://user-images.githubusercontent.com/114529951/236128605-9adf3484-a734-4f17-a142-cae984d3b63b.png)

+ SSR
+ SSR URL 等待開發
+ SS 
+ SS URL 等待開發
+ Http
+ Socks
+ Clash Url
+ VPC局域網協議

### 規則集
![image](https://user-images.githubusercontent.com/114529951/236129013-d311912e-ba33-4be8-ac15-b46c8cbd118d.png)
![image](https://user-images.githubusercontent.com/114529951/236129490-6636b9d8-de79-4eff-a320-9f439f59087a.png)

+ A 規則名
+ B 圖標 可選
+ C 預覽
+ D 設定命令 可選
+ E 撤銷命令 可選
+ F 編輯器(参考編輯器篇)

### 以太網
![image](https://user-images.githubusercontent.com/114529951/236129991-0c284157-b99e-4607-80ef-29e11da46100.png)
> 選擇出口網卡

### IP協議
![image](https://user-images.githubusercontent.com/114529951/236130093-21baaa81-61cd-4ad8-bcb6-65dc0122aac4.png)

> 支持程度有限 80%
+ Internet Protocol version 4
+ Internet Protocol version 6

### DNS
![image](https://user-images.githubusercontent.com/114529951/236130594-d9e29228-3812-444b-a4d1-482cd078af9b.png)
![image](https://user-images.githubusercontent.com/114529951/236130726-8ac84897-d318-49d6-8a37-52ac2489bcd0.png)

参考：[https://github.com/uutzlpikvq6852/vpc-pc-open-desktop/wiki/DNS-1.0](https://github.com/uutzlpikvq6852/vpc-pc-open-desktop/wiki/DNS-1.0)

# 狀態

## 連接
![T1NI)PZB55LKKA%0F0XX8Q9](https://user-images.githubusercontent.com/114529951/236182283-989978e8-4d8d-42fb-a486-a54f9c8c8e8e.png)

### 狀態
![image](https://user-images.githubusercontent.com/114529951/236182425-db3b8849-f291-4d0a-8e06-819c6dc0b3b8.png)

+ A 正在連接
+ B 關閉
+ C 超時
+ D DNS找唔到IP


![image](https://user-images.githubusercontent.com/114529951/236182203-c02d446f-215b-436f-81a5-e011e7fc4056.png)

# 編輯器
![image](https://user-images.githubusercontent.com/114529951/236123359-a31d107c-d621-422a-88ed-8ce94518ff8c.png)
## 支持語法
```yaml
DOMAIN-SUFFIX,qq.com # 網域后缀匹配
DOMAIN,www.qq.com # 網域匹配
DOMAIN-KEYWORD,qq # 網域关键字匹配
IP-CIDR,2620:0:2d0:199::7/32 # IP段匹配
IP-CIDR,192.168.1.201/32 # IP段匹配
SRC-IP-CIDR,2620:0:2d0:199::7/32 # 源IP段匹配
SRC-IP-CIDR,192.168.2.201/32 # 源IP段匹配
GEOIP,HK # GEO IP Code
DST-PORT,66 # 目标端口匹配
SRC-PORT,77 # 源端口匹配
PROCESS-NAME,Google Chrome2 # 進程名匹配
PROCESS-PATH,/Applications/Google Chrome2.app/Contents/MacOS/Google Chrome # 進程路徑匹配
https://dns.qq/dns-query # RFC 8484 DNS over HTTPS
192.168.1.2 # IPV4
2620:0:2d0:199::7 # 
localhost # 本地主機
DST-PORT-RANGE,80-88 # 目标端口範圍匹配
SRC-PORT-RANGE,80-88 # 源端口範圍匹配
```
