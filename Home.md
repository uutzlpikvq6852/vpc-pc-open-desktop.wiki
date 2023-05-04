# 白名单
> 程序只會向以下地址請求數據。 如發現其它地址，立刻卸載殺毒。
## 基礎資源
+ [https://cdn.jsdelivr.net](https://cdn.jsdelivr.net)
+ [https://raw.githubusercontent.com](https://raw.githubusercontent.com)
## generate_204
+ [http://dnet.mb.qq.com](http://dnet.mb.qq.com)
+ [http://dxp.baidu.com](http://dxp.baidu.com)
+ [http://www.google.com](http://www.google.com)
+ [http://www.youtube.com](http://www.youtube.com)
+ [http://github.com](http://github.com)
+ [http://telegram.org](http://telegram.org)
## 連通性
+ [http://edge-http.microsoft.com](http://edge-http.microsoft.com)
+ [http://connectivitycheck.gstatic.com](http://connectivitycheck.gstatic.com)
+ [http://dnet.mb.qq.com](http://dnet.mb.qq.com)
+ [http://www.google-analytics.com](http://www.google-analytics.com)
+ [http://www.google.com](http://www.google.com)
+ [http://cp.cloudflare.com](http://cp.cloudflare.com)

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
