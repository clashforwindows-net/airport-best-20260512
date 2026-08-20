# 璁㈤槄绠＄悊宸ュ叿瀹屽叏鎸囧崡

> 鍏ㄩ潰鎺屾彙 Clash 璁㈤槄绠＄悊鎶€宸э紝浠庤浆鎹€佸悎骞躲€佹洿鏂板埌妫€娴嬨€佸鍑恒€佸垎浜紝涓€绔欏紡瑙ｅ喅鏂规

---

## 鐩綍

- [璁㈤槄杞崲宸ュ叿](#璁㈤槄杞崲宸ュ叿)
- [澶氳闃呮簮鍚堝苟](#澶氳闃呮簮鍚堝苟)
- [璁㈤槄鏇存柊绠＄悊](#璁㈤槄鏇存柊绠＄悊)
- [璁㈤槄鏈夋晥鎬ф娴媇(#璁㈤槄鏈夋晥鎬ф娴?
- [璁㈤槄瀵煎嚭瀵煎叆](#璁㈤槄瀵煎嚭瀵煎叆)
- [璁㈤槄鍒嗕韩鎶€宸(#璁㈤槄鍒嗕韩鎶€宸?
- [鎺ㄨ崘璧勬簮](#鎺ㄨ崘璧勬簮)

---

## 璁㈤槄杞崲宸ュ叿

璁㈤槄杞崲鏄娇鐢ㄤ唬鐞嗗伐鍏风殑绗竴姝ャ€備笉鍚屽鎴风鏀寔涓嶅悓鐨勮闃呮牸寮忥紝鎺屾彙杞崲鎶€宸у彲浠ヨ浣犲湪鍚勭骞冲彴闂存棤缂濆垏鎹€?
### URL 鏍煎紡杞崲

#### 甯歌璁㈤槄鏍煎紡瀵规瘮

| 鏍煎紡绫诲瀷 | 鏀寔瀹㈡埛绔?| 鐗圭偣 | 杞崲闅惧害 |
|---------|-----------|------|---------|
| Base64 | V2RayN, V2RayNG | 閫氱敤鎬у己锛屽吋瀹规€уソ | 浣?|
| YAML | Clash, ClashX | 缁撴瀯娓呮櫚锛屽彲璇绘€ч珮 | 涓?|
| JSON | Surge, Quantumult X | 閰嶇疆鐏垫椿锛屽姛鑳戒赴瀵?| 涓?|
| SIP002 | Shadowrocket | iOS 鏍囧噯鏍煎紡 | 浣?|
| trojan:// | Trojan-Qt5, Igniter | 鍘熺敓鍗忚鏍煎紡 | 浣?|

#### 杞崲宸ュ叿鎺ㄨ崘

**鍦ㄧ嚎杞崲宸ュ叿**
- [ClashVIP](https://clashvip.net) - 涓撲笟璁㈤槄杞崲骞冲彴锛屾敮鎸佸绉嶆牸寮忎簰杞?- [subconverter](https://github.com/tindy2013/subconverter) - 寮€婧愯浆鎹㈠悗绔?- [sub-web](https://github.com/CareyWang/sub-web) - 鍙鍖栬浆鎹㈢晫闈?
**鏈湴杞崲鑴氭湰**

```powershell
# PowerShell 璁㈤槄鏍煎紡杞崲鑴氭湰
param(
    [Parameter(Mandatory=$true)]
    [string]$SubscriptionUrl,
    
    [ValidateSet("clash","v2ray","surge","quantumult")]
    [string]$TargetFormat = "clash",
    
    [string]$OutputPath = ".\config.yaml"
)

# 鑾峰彇璁㈤槄鍐呭
Write-Host "姝ｅ湪鑾峰彇璁㈤槄鍐呭..." -ForegroundColor Cyan
try {
    $headers = @{
        "User-Agent" = "ClashForWindows/1.0"
    }
    $content = Invoke-RestMethod -Uri $SubscriptionUrl -Headers $headers -TimeoutSec 30
}
catch {
    Write-Error "璁㈤槄鑾峰彇澶辫触: $_"
    exit 1
}

# Base64 瑙ｇ爜锛堝鏋滈渶瑕侊級
try {
    $decoded = [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($content))
    $content = $decoded
}
catch {
    # 鍐呭鍙兘宸茬粡鏄В鐮佸悗鐨勬牸寮?}

# 鏍煎紡杞崲閫昏緫
switch ($TargetFormat) {
    "clash" {
        Write-Host "杞崲涓?Clash YAML 鏍煎紡..." -ForegroundColor Yellow
        
        # 瑙ｆ瀽鑺傜偣骞舵瀯寤?Clash 閰嶇疆
        $config = @"
proxies:
"

        # 鎻愬彇鑺傜偣淇℃伅锛堢ず渚嬮€昏緫锛?        $lines = $content -split "`n"
        foreach ($line in $lines) {
            if ($line -match "vmess://|vless://|trojan://|ss://") {
                # 鑺傜偣瑙ｆ瀽閫昏緫
                $config += "  - {name: 'Node-XXX', type: vmess, server: example.com, port: 443}`n"
            }
        }
        
        $config += @"
proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - AUTO
      - Node-XXX

  - name: AUTO
    type: url-test
    proxies:
      - Node-XXX
    url: 'http://www.gstatic.com/generate_204'
    interval: 300

rules:
  - MATCH,PROXY
"@
        
        $content = $config
    }
    
    "v2ray" {
        Write-Host "杞崲涓?V2Ray 鏍煎紡..." -ForegroundColor Yellow
        # V2Ray 鏍煎紡杞崲閫昏緫
    }
}

# 淇濆瓨鍒版枃浠?$content | Out-File -FilePath $OutputPath -Encoding UTF8
Write-Host "杞崲瀹屾垚锛屾枃浠朵繚瀛樿嚦: $OutputPath" -ForegroundColor Green

# 鏄剧ず缁熻淇℃伅
Write-Host "`n=== 杞崲缁熻 ===" -ForegroundColor Cyan
Write-Host "鐩爣鏍煎紡: $TargetFormat"
Write-Host "鏂囦欢澶у皬: $((Get-Item $OutputPath).Length) 瀛楄妭"
Write-Host "鏇存柊鏃堕棿: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')"
```

### Base64 缂栬В鐮佽瑙?
#### 缂栫爜鍘熺悊涓庡簲鐢?
Base64 鏄闃呴摼鎺ヤ紶杈撶殑鍩虹缂栫爜鏂瑰紡锛岀悊瑙ｅ叾鍘熺悊鏈夊姪浜庡鐞嗗悇绉嶈闃呴棶棰樸€?
```bash
#!/bin/bash
# Bash Base64 缂栬В鐮佸伐鍏?
# 缂栫爜璁㈤槄閾炬帴
encode_subscription() {
    local content="$1"
    echo -n "$content" | base64 -w 0
}

# 瑙ｇ爜璁㈤槄閾炬帴
decode_subscription() {
    local encoded="$1"
    echo "$encoded" | base64 -d
}

# 浠庢枃浠剁紪鐮?encode_file() {
    local file="$1"
    if [[ -f "$file" ]]; then
        base64 -w 0 "$file"
    else
        echo "鏂囦欢涓嶅瓨鍦? $file"
        return 1
    fi
}

# 妫€娴嬬紪鐮佺被鍨?detect_encoding() {
    local input="$1"
    
    # 妫€娴嬫槸鍚︿负 Base64
    if [[ "$input" =~ ^[A-Za-z0-9+/=]+$ ]]; then
        echo "Base64 缂栫爜"
        
        # 灏濊瘯瑙ｇ爜
        local decoded=$(echo "$input" | base64 -d 2>/dev/null)
        if [[ $? -eq 0 && -n "$decoded" ]]; then
            echo "瑙ｇ爜缁撴灉闀垮害: ${#decoded} 瀛楄妭"
            
            # 妫€娴嬭В鐮佸悗鍐呭绫诲瀷
            if [[ "$decoded" =~ "vmess://" ]]; then
                echo "鍐呭绫诲瀷: V2Ray 璁㈤槄"
            elif [[ "$decoded" =~ "proxies:" ]]; then
                echo "鍐呭绫诲瀷: Clash 閰嶇疆"
            elif [[ "$decoded" =~ "trojan://" ]]; then
                echo "鍐呭绫诲瀷: Trojan 璁㈤槄"
            fi
        fi
    else
        echo "鍘熷鏂囨湰"
    fi
}

# URL 瀹夊叏 Base64 缂栫爜
urlsafe_encode() {
    local content="$1"
    echo -n "$content" | base64 -w 0 | tr '+/' '-_' | tr -d '='
}

# URL 瀹夊叏 Base64 瑙ｇ爜
urlsafe_decode() {
    local encoded="$1"
    local padding=$(( 4 - (${#encoded} % 4) ))
    [[ $padding -ne 4 ]] && encoded+=$(printf '=%.0s' $(seq 1 $padding))
    echo "$encoded" | tr '_-' '/+' | base64 -d
}

# 涓昏彍鍗?show_menu() {
    echo "========================================="
    echo "    Base64 璁㈤槄缂栬В鐮佸伐鍏?
    echo "========================================="
    echo "1. 缂栫爜鏂囨湰"
    echo "2. 瑙ｇ爜 Base64"
    echo "3. 缂栫爜鏂囦欢"
    echo "4. 妫€娴嬬紪鐮佺被鍨?
    echo "5. URL 瀹夊叏缂栫爜"
    echo "6. URL 瀹夊叏瑙ｇ爜"
    echo "0. 閫€鍑?
    echo "========================================="
}

# 浜や簰妯″紡
interactive_mode() {
    while true; do
        show_menu
        read -p "璇烽€夋嫨鎿嶄綔: " choice
        
        case $choice in
            1)
                read -p "杈撳叆瑕佺紪鐮佺殑鏂囨湰: " text
                encode_subscription "$text"
                ;;
            2)
                read -p "杈撳叆 Base64 缂栫爜: " encoded
                decode_subscription "$encoded"
                ;;
            3)
                read -p "杈撳叆鏂囦欢璺緞: " filepath
                encode_file "$filepath"
                ;;
            4)
                read -p "杈撳叆寰呮娴嬪唴瀹? " content
                detect_encoding "$content"
                ;;
            5)
                read -p "杈撳叆瑕佺紪鐮佺殑鏂囨湰: " text
                urlsafe_encode "$text"
                ;;
            6)
                read -p "杈撳叆 URL 瀹夊叏缂栫爜: " encoded
                urlsafe_decode "$encoded"
                ;;
            0)
                echo "閫€鍑哄伐鍏?
                exit 0
                ;;
            *)
                echo "鏃犳晥閫夋嫨"
                ;;
        esac
        echo ""
    done
}

# 鎵ц
interactive_mode
```

### Clash 鏍煎紡杞崲鎶€宸?
#### 浠庡叾浠栨牸寮忚浆鎹㈠埌 Clash

**V2Ray 鈫?Clash**

```powershell
# V2Ray 璁㈤槄杞?Clash 閰嶇疆
function Convert-V2RayToClash {
    param(
        [string]$V2RaySubscriptionUrl,
        [string]$OutputPath = ".\clash_config.yaml"
    )
    
    # 鑾峰彇 V2Ray 璁㈤槄
    $v2rayContent = Invoke-RestMethod -Uri $V2RaySubscriptionUrl
    
    # 灏濊瘯 Base64 瑙ｇ爜
    try {
        $decoded = [System.Text.Encoding]::UTF8.GetString(
            [System.Convert]::FromBase64String($v2rayContent)
        )
        $v2rayContent = $decoded
    } catch {}
    
    # 瑙ｆ瀽 vmess 閾炬帴
    $nodes = @()
    $vmessLinks = $v2rayContent -split "`n" | Where-Object { $_ -match "^vmess://" }
    
    foreach ($link in $vmessLinks) {
        try {
            # 瑙ｇ爜 vmess 閾炬帴
            $base64Part = $link -replace "^vmess://", ""
            $padding = 4 - ($base64Part.Length % 4)
            if ($padding -ne 4) {
                $base64Part += "=" * $padding
            }
            
            $vmessJson = [System.Text.Encoding]::UTF8.GetString(
                [System.Convert]::FromBase64String($base64Part)
            ) | ConvertFrom-Json
            
            # 鏋勫缓 Clash 鑺傜偣閰嶇疆
            $node = @{
                name = $vmessJson.ps
                type = "vmess"
                server = $vmessJson.add
                port = [int]$vmessJson.port
                uuid = $vmessJson.id
                alterId = [int]$vmessJson.aid
                cipher = $vmessJson.scy
                network = $vmessJson.net
            }
            
            # WebSocket 閰嶇疆
            if ($vmessJson.net -eq "ws") {
                $node["ws-path"] = $vmessJson.path
                $node["ws-headers"] = @{
                    Host = $vmessJson.host
                }
            }
            
            # TLS 閰嶇疆
            if ($vmessJson.tls -eq "tls") {
                $node["tls"] = $true
            }
            
            $nodes += $node
        }
        catch {
            Write-Warning "鑺傜偣瑙ｆ瀽澶辫触: $link"
        }
    }
    
    # 鏋勫缓 Clash 閰嶇疆
    $clashConfig = @{
        proxies = $nodes
        "proxy-groups" = @(
            @{
                name = "PROXY"
                type = "select"
                proxies = @("AUTO") + ($nodes | ForEach-Object { $_.name })
            },
            @{
                name = "AUTO"
                type = "url-test"
                proxies = $nodes | ForEach-Object { $_.name }
                url = "http://www.gstatic.com/generate_204"
                interval = 300
            }
        )
        rules = @("MATCH,PROXY")
    }
    
    # 杞崲涓?YAML
    $yaml = $clashConfig | ConvertTo-Yaml -Depth 10
    $yaml | Out-File -FilePath $OutputPath -Encoding UTF8
    
    Write-Host "杞崲瀹屾垚: 鎵惧埌 $($nodes.Count) 涓妭鐐? -ForegroundColor Green
    return $nodes.Count
}
```

---

## 澶氳闃呮簮鍚堝苟

鍚堝苟澶氫釜璁㈤槄婧愬彲浠ュ疄鐜拌礋杞藉潎琛°€佹彁楂樺彲鐢ㄦ€э紝鏄繘闃剁敤鎴风殑蹇呭鎶€鑳姐€?
### 澶氭簮璁㈤槄绛栫暐

#### 璁㈤槄婧愬垎绫讳笌浼樺厛绾?
| 璁㈤槄绫诲瀷 | 鐗圭偣 | 寤鸿浼樺厛绾?| 閫傜敤鍦烘櫙 |
|---------|------|-----------|---------|
| IPLC 涓撶嚎 | 浣庡欢杩燂紝楂樼ǔ瀹?| 猸愨瓙猸愨瓙猸?| 娓告垙銆佽棰戜細璁?|
| BGP 绾胯矾 | 璐ㄩ噺濂斤紝浠锋牸閫備腑 | 猸愨瓙猸愨瓙 | 鏃ュ父浣跨敤 |
| 鏅€氱嚎璺?| 鎴愭湰浣庯紝鑺傜偣澶?| 猸愨瓙猸?| 缃戦〉娴忚 |
| 鍏嶈垂鑺傜偣 | 璐ㄩ噺鍙傚樊涓嶉綈 | 猸愨瓙 | 搴旀€ュ鐢?|

#### 鍚堝苟绛栫暐璁捐

**绛栫暐涓€锛氭寜鍦板尯鍒嗛厤**

```yaml
# Clash 澶氳闃呮簮鍚堝苟閰嶇疆
proxy-providers:
  # 璁㈤槄婧?锛氶娓妭鐐?  hk-provider:
    type: http
    url: "https://clashvip.net/subscribe/hk_nodes.yaml"
    interval: 3600
    path: ./providers/hk.yaml
    health-check:
      enable: true
      url: http://www.gstatic.com/generate_204
      interval: 300
  
  # 璁㈤槄婧?锛氭棩鏈妭鐐?  jp-provider:
    type: http
    url: "https://clashvip.net/subscribe/jp_nodes.yaml"
    interval: 3600
    path: ./providers/jp.yaml
    health-check:
      enable: true
      url: http://www.gstatic.com/generate_204
      interval: 300
  
  # 璁㈤槄婧?锛氱編鍥借妭鐐?  us-provider:
    type: http
    url: "https://vpsvip.net/subscribe/us_nodes.yaml"
    interval: 3600
    path: ./providers/us.yaml
    health-check:
      enable: true
      url: http://www.gstatic.com/generate_204
      interval: 300

proxy-groups:
  # 棣欐腐缁?  - name: HK-GROUP
    type: url-test
    use:
      - hk-provider
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
  
  # 鏃ユ湰缁?  - name: JP-GROUP
    type: url-test
    use:
      - jp-provider
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
  
  # 缇庡浗缁?  - name: US-GROUP
    type: url-test
    use:
      - us-provider
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
  
  # 鍏ㄥ眬閫夋嫨缁?  - name: GLOBAL
    type: select
    proxies:
      - HK-GROUP
      - JP-GROUP
      - US-GROUP
      - DIRECT

rules:
  # 棣欐腐鐩稿叧鍩熷悕
  - DOMAIN-SUFFIX,hk,HK-GROUP
  - DOMAIN-KEYWORD,hongkong,HK-GROUP
  
  # 鏃ユ湰鐩稿叧鍩熷悕
  - DOMAIN-SUFFIX,jp,JP-GROUP
  - DOMAIN-KEYWORD,japan,JP-GROUP
  
  # 缇庡浗鐩稿叧鍩熷悕
  - DOMAIN-SUFFIX,us,US-GROUP
  - DOMAIN-KEYWORD,usa,US-GROUP
  
  # 榛樿瑙勫垯
  - GEOIP,CN,DIRECT
  - MATCH,GLOBAL
```

**绛栫暐浜岋細璐熻浇鍧囪　**

```yaml
# 璐熻浇鍧囪　閰嶇疆
proxy-groups:
  # 涓昏礋杞藉潎琛＄粍
  - name: LOAD-BALANCE
    type: load-balance
    use:
      - hk-provider
      - jp-provider
      - us-provider
    url: http://www.gstatic.com/generate_204
    interval: 300
    strategy: round-robin  # 杞绛栫暐
  
  # 澶囩敤缁勶紙涓昏妭鐐规晠闅滄椂鍒囨崲锛?  - name: FALLBACK
    type: fallback
    use:
      - hk-provider
      - jp-provider
      - us-provider
    url: http://www.gstatic.com/generate_204
    interval: 300
```

### 鏅鸿兘璺敱瑙勫垯

#### 鍩轰簬鍦烘櫙鐨勮矾鐢遍厤缃?
```yaml
# 鍦烘櫙鍖栬矾鐢辫鍒?rules:
  # === 娴佸獟浣撹В閿?===
  # Netflix
  - DOMAIN-SUFFIX,netflix.com,NETFLIX-GROUP
  - DOMAIN-SUFFIX,nflxvideo.net,NETFLIX-GROUP
  - DOMAIN-SUFFIX,nflxso.net,NETFLIX-GROUP
  
  # Disney+
  - DOMAIN-SUFFIX,disneyplus.com,DISNEY-GROUP
  - DOMAIN-SUFFIX,cdn.disneyplus.com,DISNEY-GROUP
  
  # YouTube
  - DOMAIN-SUFFIX,youtube.com,YOUTUBE-GROUP
  - DOMAIN-SUFFIX,googlevideo.com,YOUTUBE-GROUP
  - DOMAIN-SUFFIX,ytimg.com,YOUTUBE-GROUP
  
  # === 娓告垙鍔犻€?===
  # Steam
  - DOMAIN-SUFFIX,steampowered.com,GAME-GROUP
  - DOMAIN-SUFFIX,steamcommunity.com,GAME-GROUP
  - DOMAIN-SUFFIX,steamstatic.com,GAME-GROUP
  
  # Epic Games
  - DOMAIN-SUFFIX,epicgames.com,GAME-GROUP
  - DOMAIN-SUFFIX,unrealengine.com,GAME-GROUP
  
  # === 绀句氦濯掍綋 ===
  # Telegram
  - DOMAIN-SUFFIX,telegram.org,TELEGRAM-GROUP
  - DOMAIN-SUFFIX,t.me,TELEGRAM-GROUP
  - IP-CIDR,91.108.0.0/16,TELEGRAM-GROUP
  - IP-CIDR,109.239.140.0/24,TELEGRAM-GROUP
  
  # Twitter/X
  - DOMAIN-SUFFIX,twitter.com,TWITTER-GROUP
  - DOMAIN-SUFFIX,twimg.com,TWITTER-GROUP
  - DOMAIN-SUFFIX,x.com,TWITTER-GROUP
  
  # === AI 鏈嶅姟 ===
  # ChatGPT
  - DOMAIN-SUFFIX,openai.com,CHATGPT-GROUP
  - DOMAIN-SUFFIX,ai.com,CHATGPT-GROUP
  
  # Claude
  - DOMAIN-SUFFIX,anthropic.com,CLAUDE-GROUP
  
  # === 鍥藉唴鐩磋繛 ===
  - GEOIP,CN,DIRECT
  - DOMAIN-SUFFIX,cn,DIRECT
  
  # === 鏈€缁堣鍒?===
  - MATCH,GLOBAL
```

---

## 璁㈤槄鏇存柊绠＄悊

鏈夋晥鐨勮闃呮洿鏂扮鐞嗗彲浠ョ‘淇濆缁堜娇鐢ㄦ渶鏂般€佹渶浼樼殑鑺傜偣閰嶇疆銆?
### 鑷姩鏇存柊閰嶇疆

#### Clash for Windows 鑷姩鏇存柊

```json
// config.yaml 鑷姩鏇存柊閰嶇疆
subscription:
  auto-update: true
  update-interval: 3600  # 鏇存柊闂撮殧锛堢锛?  
  # 澶氳闃呮簮閰嶇疆
  subscriptions:
    - name: "涓昏闃?
      url: "https://clashvip.net/subscribe/main"
      update-interval: 1800
      enabled: true
      
    - name: "澶囩敤璁㈤槄"
      url: "https://vpsvip.net/subscribe/backup"
      update-interval: 3600
      enabled: true
      
    - name: "IPLC涓撶嚎"
      url: "https://clash-for-windows.net/subscribe/iplc"
      update-interval: 7200
      enabled: true

# 鏇存柊澶辫触閲嶈瘯閰嶇疆
retry:
  max-attempts: 3
  delay: 300  # 閲嶈瘯寤惰繜锛堢锛?  
# 鏇存柊閫氱煡
notification:
  on-update: true
  on-error: true
  channels:
    - type: webhook
      url: "https://your-webhook-url"
```

#### 瀹氭椂鏇存柊鑴氭湰

```powershell
# PowerShell 璁㈤槄鑷姩鏇存柊鑴氭湰
# 鏀寔澶氳闃呮簮銆佸け璐ラ噸璇曘€佹棩蹇楄褰?
param(
    [string]$ConfigPath = ".\subscriptions.json",
    [string]$LogPath = ".\update_log.txt",
    [int]$MaxRetries = 3,
    [int]$RetryDelay = 60
)

# 閰嶇疆鏂囦欢缁撴瀯
<#
subscriptions.json 绀轰緥:
{
    "subscriptions": [
        {
            "name": "涓昏闃?,
            "url": "https://clashvip.net/subscribe/main",
            "output": ".\configs\main.yaml",
            "enabled": true,
            "lastUpdate": "",
            "nodeCount": 0
        }
    ]
}
#>

# 鏃ュ織鍑芥暟
function Write-Log {
    param(
        [string]$Message,
        [ValidateSet("INFO","WARN","ERROR","SUCCESS")]
        [string]$Level = "INFO"
    )
    
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    $logEntry = "[$timestamp] [$Level] $Message"
    
    # 鎺у埗鍙拌緭鍑猴紙甯﹂鑹诧級
    switch ($Level) {
        "INFO"    { Write-Host $logEntry -ForegroundColor Cyan }
        "WARN"    { Write-Host $logEntry -ForegroundColor Yellow }
        "ERROR"   { Write-Host $logEntry -ForegroundColor Red }
        "SUCCESS" { Write-Host $logEntry -ForegroundColor Green }
    }
    
    # 鏂囦欢杈撳嚭
    $logEntry | Out-File -FilePath $LogPath -Append -Encoding UTF8
}

# 鑾峰彇璁㈤槄鍐呭
function Get-Subscription {
    param(
        [string]$Url,
        [int]$MaxRetries = 3,
        [int]$RetryDelay = 60
    )
    
    $attempt = 0
    $headers = @{
        "User-Agent" = "ClashForWindows/1.0"
        "Accept" = "*/*"
    }
    
    while ($attempt -lt $MaxRetries) {
        $attempt++
        try {
            Write-Log "灏濊瘯鑾峰彇璁㈤槄 (绗?$attempt 娆?: $Url" -Level INFO
            
            $response = Invoke-WebRequest -Uri $Url -Headers $headers -TimeoutSec 30 -UseBasicParsing
            
            if ($response.StatusCode -eq 200) {
                Write-Log "璁㈤槄鑾峰彇鎴愬姛" -Level SUCCESS
                return @{
                    Success = $true
                    Content = $response.Content
                    StatusCode = $response.StatusCode
                }
            }
        }
        catch {
            Write-Log "鑾峰彇澶辫触: $($_.Exception.Message)" -Level WARN
            
            if ($attempt -lt $MaxRetries) {
                Write-Log "绛夊緟 ${RetryDelay} 绉掑悗閲嶈瘯..." -Level INFO
                Start-Sleep -Seconds $RetryDelay
            }
        }
    }
    
    return @{
        Success = $false
        Content = $null
        StatusCode = 0
        Error = "杈惧埌鏈€澶ч噸璇曟鏁?
    }
}

# 瑙ｆ瀽璁㈤槄鍐呭
function Parse-Subscription {
    param([string]$Content)
    
    # 灏濊瘯 Base64 瑙ｇ爜
    try {
        $decoded = [System.Text.Encoding]::UTF8.GetString(
            [System.Convert]::FromBase64String($Content)
        )
        
        # 妫€娴嬫牸寮?        if ($decoded -match "^proxies:" -or $decoded -match "^proxies:$") {
            Write-Log "妫€娴嬪埌 Clash YAML 鏍煎紡" -Level INFO
            return @{
                Format = "Clash"
                Content = $decoded
                Nodes = ($decoded -split "`n" | Where-Object { $_ -match "^  - name:" }).Count
            }
        }
        elseif ($decoded -match "vmess://|vless://|trojan://") {
            Write-Log "妫€娴嬪埌 Base64 缂栫爜鑺傜偣鍒楄〃" -Level INFO
            $nodeCount = ($decoded -split "`n" | Where-Object { $_ -match "^vmess://|^vless://|^trojan://|^ss://" }).Count
            return @{
                Format = "Base64"
                Content = $decoded
                Nodes = $nodeCount
            }
        }
        else {
            Write-Log "鏈煡璁㈤槄鏍煎紡" -Level WARN
            return @{
                Format = "Unknown"
                Content = $Content
                Nodes = 0
            }
        }
    }
    catch {
        # 鍙兘宸茬粡鏄?YAML 鏍煎紡
        if ($Content -match "^proxies:") {
            Write-Log "妫€娴嬪埌鍘熷 Clash YAML 鏍煎紡" -Level INFO
            $nodeCount = ($Content -split "`n" | Where-Object { $_ -match "^  - name:" }).Count
            return @{
                Format = "Clash"
                Content = $Content
                Nodes = $nodeCount
            }
        }
        
        Write-Log "璁㈤槄瑙ｆ瀽澶辫触" -Level ERROR
        return $null
    }
}

# 涓绘洿鏂版祦绋?function Update-Subscriptions {
    # 鍔犺浇閰嶇疆
    if (-not (Test-Path $ConfigPath)) {
        Write-Log "閰嶇疆鏂囦欢涓嶅瓨鍦? $ConfigPath" -Level ERROR
        return
    }
    
    $config = Get-Content $ConfigPath -Raw | ConvertFrom-Json
    
    Write-Log "========== 寮€濮嬫洿鏂拌闃?==========" -Level INFO
    Write-Log "璁㈤槄婧愭暟閲? $($config.subscriptions.Count)" -Level INFO
    
    $results = @()
    
    foreach ($sub in $config.subscriptions) {
        if (-not $sub.enabled) {
            Write-Log "璺宠繃宸茬鐢ㄨ闃? $($sub.name)" -Level WARN
            continue
        }
        
        Write-Log "`n--- 鏇存柊璁㈤槄: $($sub.name) ---" -Level INFO
        
        # 鑾峰彇璁㈤槄
        $fetchResult = Get-Subscription -Url $sub.url -MaxRetries $MaxRetries -RetryDelay $RetryDelay
        
        if ($fetchResult.Success) {
            # 瑙ｆ瀽璁㈤槄
            $parseResult = Parse-Subscription -Content $fetchResult.Content
            
            if ($parseResult) {
                # 淇濆瓨鍒版枃浠?                $outputDir = Split-Path $sub.output -Parent
                if ($outputDir -and -not (Test-Path $outputDir)) {
                    New-Item -Path $outputDir -ItemType Directory -Force | Out-Null
                }
                
                $parseResult.Content | Out-File -FilePath $sub.output -Encoding UTF8 -NoNewline
                
                Write-Log "璁㈤槄宸蹭繚瀛? $($sub.output)" -Level SUCCESS
                Write-Log "鑺傜偣鏁伴噺: $($parseResult.Nodes)" -Level INFO
                
                # 鏇存柊閰嶇疆
                $sub.lastUpdate = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
                $sub.nodeCount = $parseResult.Nodes
                
                $results += @{
                    Name = $sub.name
                    Status = "鎴愬姛"
                    Nodes = $parseResult.Nodes
                    Time = $sub.lastUpdate
                }
            }
            else {
                Write-Log "璁㈤槄瑙ｆ瀽澶辫触: $($sub.name)" -Level ERROR
                $results += @{
                    Name = $sub.name
                    Status = "瑙ｆ瀽澶辫触"
                    Nodes = 0
                    Time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
                }
            }
        }
        else {
            Write-Log "璁㈤槄鑾峰彇澶辫触: $($sub.name)" -Level ERROR
            $results += @{
                Name = $sub.name
                Status = "鑾峰彇澶辫触"
                Nodes = 0
                Time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
            }
        }
    }
    
    # 淇濆瓨鏇存柊鍚庣殑閰嶇疆
    $config | ConvertTo-Json -Depth 10 | Out-File -FilePath $ConfigPath -Encoding UTF8
    
    # 杈撳嚭姹囨€?    Write-Log "`n========== 鏇存柊姹囨€?==========" -Level INFO
    $results | ForEach-Object {
        Write-Log "$($_.Name): $($_.Status) - $($_.Nodes) 鑺傜偣 - $($_.Time)" -Level $(if ($_.Status -eq "鎴愬姛") { "SUCCESS" } else { "ERROR" })
    }
    
    Write-Log "========== 鏇存柊瀹屾垚 ==========" -Level INFO
    
    return $results
}

# 鎵ц鏇存柊
Update-Subscriptions
```

### 鏇存柊棰戠巼涓庣増鏈帶鍒?
#### 寤鸿鏇存柊棰戠巼

| 璁㈤槄绫诲瀷 | 寤鸿棰戠巼 | 鐞嗙敱 |
|---------|---------|------|
| 鍏嶈垂璁㈤槄 | 30-60 鍒嗛挓 | 鑺傜偣棰戠箒澶辨晥锛岄渶鍙婃椂鏇存柊 |
| 鏅€氫粯璐?| 2-4 灏忔椂 | 鑺傜偣鐩稿绋冲畾锛岄€傚害鏇存柊 |
| 楂樼涓撶嚎 | 6-12 灏忔椂 | 鏋侀珮绋冲畾鎬э紝鍑忓皯涓嶅繀瑕佺殑鏇存柊 |
| 鑷缓鑺傜偣 | 24 灏忔椂鎴栨墜鍔?| 瀹屽叏鍙帶锛屾寜闇€鏇存柊 |

#### 鐗堟湰鎺у埗瀹炶返

```bash
#!/bin/bash
# 璁㈤槄鐗堟湰鎺у埗绯荤粺

VERSION_DIR="./subscription_versions"
CURRENT_DIR="./current"
MAX_VERSIONS=30  # 淇濈暀鏈€杩?0涓増鏈?
# 鍒濆鍖栫増鏈洰褰?init_version_control() {
    mkdir -p "$VERSION_DIR"
    mkdir -p "$CURRENT_DIR"
}

# 淇濆瓨鏂扮増鏈?save_version() {
    local subscription_name="$1"
    local content="$2"
    
    init_version_control
    
    local timestamp=$(date +%Y%m%d_%H%M%S)
    local version_file="${VERSION_DIR}/${subscription_name}_${timestamp}.yaml"
    
    # 淇濆瓨鐗堟湰鏂囦欢
    echo "$content" > "$version_file"
    
    # 鍒涘缓杞摼鎺ユ寚鍚戝綋鍓嶇増鏈?    ln -sf "$version_file" "${CURRENT_DIR}/${subscription_name}.yaml"
    
    echo "鐗堟湰宸蹭繚瀛? $version_file"
    
    # 娓呯悊鏃х増鏈?    cleanup_old_versions "$subscription_name"
}

# 娓呯悊鏃х増鏈?cleanup_old_versions() {
    local subscription_name="$1"
    
    # 鑾峰彇鎵€鏈夌増鏈枃浠讹紙鎸夋椂闂存帓搴忥級
    local versions=($(ls -t "${VERSION_DIR}/${subscription_name}_"*.yaml 2>/dev/null))
    
    local count=${#versions[@]}
    
    if [ $count -gt $MAX_VERSIONS ]; then
        local delete_count=$((count - MAX_VERSIONS))
        
        echo "鍙戠幇 $count 涓増鏈紝灏嗗垹闄ゆ渶鏃х殑 $delete_count 涓増鏈?
        
        # 鍒犻櫎鏈€鏃х殑鐗堟湰
        for ((i=$delete_count; i<$count; i++)); do
            rm -f "${versions[$i]}"
            echo "宸插垹闄? ${versions[$i]}"
        done
    fi
}

# 鍥炴粴鍒版寚瀹氱増鏈?rollback_version() {
    local subscription_name="$1"
    local target_timestamp="$2"  # 鍙€夛紝鏍煎紡: YYYYMMDD_HHMMSS
    
    if [ -n "$target_timestamp" ]; then
        # 鍥炴粴鍒版寚瀹氱増鏈?        local target_file="${VERSION_DIR}/${subscription_name}_${target_timestamp}.yaml"
        
        if [ -f "$target_file" ]; then
            ln -sf "$target_file" "${CURRENT_DIR}/${subscription_name}.yaml"
            echo "宸插洖婊氬埌: $target_file"
        else
            echo "閿欒: 鐗堟湰鏂囦欢涓嶅瓨鍦?
            return 1
        fi
    else
        # 鍥炴粴鍒颁笂涓€涓増鏈?        local current_file=$(readlink -f "${CURRENT_DIR}/${subscription_name}.yaml")
        local versions=($(ls -t "${VERSION_DIR}/${subscription_name}_"*.yaml 2>/dev/null))
        
        for version in "${versions[@]}"; do
            if [ "$version" != "$current_file" ]; then
                ln -sf "$version" "${CURRENT_DIR}/${subscription_name}.yaml"
                echo "宸插洖婊氬埌: $version"
                return 0
            fi
        done
        
        echo "閿欒: 娌℃湁鍙洖婊氱殑鐗堟湰"
        return 1
    fi
}

# 鏌ョ湅鐗堟湰鍘嗗彶
show_history() {
    local subscription_name="$1"
    local count="${2:-10}"  # 榛樿鏄剧ず鏈€杩?0涓増鏈?    
    echo "=== $subscription_name 鐗堟湰鍘嗗彶 ==="
    
    local versions=($(ls -t "${VERSION_DIR}/${subscription_name}_"*.yaml 2>/dev/null | head -n $count))
    
    local i=1
    for version in "${versions[@]}"; do
        local filename=$(basename "$version")
        local timestamp=$(echo "$filename" | sed "s/${subscription_name}_//" | sed 's/.yaml//')
        
        # 鏍煎紡鍖栨椂闂存埑
        local formatted_time=$(echo "$timestamp" | sed 's/_/ /' | sed 's/\(....\)\(..\)\(..\)_\(..\)\(..\)\(..\)/\1-\2-\3 \4:\5:\6/')
        
        local size=$(stat -c%s "$version" 2>/dev/null || stat -f%z "$version" 2>/dev/null)
        
        # 妫€鏌ユ槸鍚︿负褰撳墠鐗堟湰
        local current=""
        if [ "$(readlink -f "${CURRENT_DIR}/${subscription_name}.yaml")" = "$version" ]; then
            current=" [褰撳墠]"
        fi
        
        echo "$i. $formatted_time - ${size}瀛楄妭$current"
        ((i++))
    done
}

# 姣旇緝涓や釜鐗堟湰
diff_versions() {
    local subscription_name="$1"
    local timestamp1="$2"
    local timestamp2="$3"
    
    local file1="${VERSION_DIR}/${subscription_name}_${timestamp1}.yaml"
    local file2="${VERSION_DIR}/${subscription_name}_${timestamp2}.yaml"
    
    if [ -f "$file1" ] && [ -f "$file2" ]; then
        echo "=== 鐗堟湰瀵规瘮 ==="
        echo "鐗堟湰1: $timestamp1"
        echo "鐗堟湰2: $timestamp2"
        echo ""
        diff -u "$file1" "$file2"
    else
        echo "閿欒: 鐗堟湰鏂囦欢涓嶅瓨鍦?
        return 1
    fi
}

# 浣跨敤绀轰緥
# save_version "main" "$(cat ./new_config.yaml)"
# show_history "main" 20
# rollback_version "main" "20260820_100000"
```

---

## 璁㈤槄鏈夋晥鎬ф娴?
瀹氭湡妫€娴嬭闃呮湁鏁堟€у彲浠ュ強鏃跺彂鐜板け鏁堣妭鐐癸紝纭繚杩炴帴绋冲畾銆?
### 杩囨湡妫€娴嬫満鍒?
#### 澶氱淮搴︽娴嬬瓥鐣?
```powershell
# PowerShell 璁㈤槄鏈夋晥鎬ф娴嬭剼鏈?# 妫€娴嬮」鐩細杩囨湡鏃堕棿銆佹祦閲忎綑棰濄€佽妭鐐硅繛閫氭€с€侀€熷害娴嬭瘯

param(
    [Parameter(Mandatory=$true)]
    [string]$SubscriptionUrl,
    
    [string]$OutputReport = ".\subscription_report.html",
    
    [ValidateRange(1,100)]
    [int]$PingCount = 5,
    
    [ValidateRange(1,10)]
    [int]$SpeedTestNodes = 3
)

# 妫€娴嬬粨鏋滃璞?$妫€娴嬬粨鏋?= @{
    璁㈤槄URL = $SubscriptionUrl
    妫€娴嬫椂闂?= Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    璁㈤槄鐘舵€?= "鏈煡"
    鑺傜偣鎬绘暟 = 0
    鏈夋晥鑺傜偣 = 0
    澶辨晥鑺傜偣 = 0
    娴侀噺淇℃伅 = "鏈煡"
    杩囨湡鏃堕棿 = "鏈煡"
    鑺傜偣璇︽儏 = @()
}

# 1. 璁㈤槄鍙敤鎬ф娴?Write-Host "姝ｅ湪妫€娴嬭闃呭彲鐢ㄦ€?.." -ForegroundColor Cyan
try {
    $headers = @{
        "User-Agent" = "ClashForWindows/1.0"
    }
    $response = Invoke-WebRequest -Uri $SubscriptionUrl -Headers $headers -TimeoutSec 30 -UseBasicParsing
    
    if ($response.StatusCode -eq 200) {
        $妫€娴嬬粨鏋?璁㈤槄鐘舵€?= "姝ｅ父"
        $content = $response.Content
        
        # 灏濊瘯 Base64 瑙ｇ爜
        try {
            $decoded = [System.Text.Encoding]::UTF8.GetString(
                [System.Convert]::FromBase64String($content)
            )
            $content = $decoded
        } catch {}
        
        Write-Host "璁㈤槄鑾峰彇鎴愬姛" -ForegroundColor Green
    }
    else {
        $妫€娴嬬粨鏋?璁㈤槄鐘舵€?= "寮傚父 (HTTP $($response.StatusCode))"
        Write-Host "璁㈤槄鑾峰彇澶辫触: HTTP $($response.StatusCode)" -ForegroundColor Red
        return $妫€娴嬬粨鏋?    }
}
catch {
    $妫€娴嬬粨鏋?璁㈤槄鐘舵€?= "澶辫触 ($($_.Exception.Message))"
    Write-Host "璁㈤槄鑾峰彇澶辫触: $($_.Exception.Message)" -ForegroundColor Red
    return $妫€娴嬬粨鏋?}

# 2. 瑙ｆ瀽璁㈤槄淇℃伅
Write-Host "姝ｅ湪瑙ｆ瀽璁㈤槄淇℃伅..." -ForegroundColor Cyan

# 鎻愬彇娴侀噺淇℃伅锛堝鏋滄湁锛?if ($response.Headers.'subscription-userinfo') {
    $userInfo = $response.Headers.'subscription-userinfo'
    if ($userInfo -match "upload=(\d+)") {
        $upload = [math]::Round([int]$Matches[1] / 1GB, 2)
    }
    if ($userInfo -match "download=(\d+)") {
        $download = [math]::Round([int]$Matches[1] / 1GB, 2)
    }
    if ($userInfo -match "total=(\d+)") {
        $total = [math]::Round([int]$Matches[1] / 1GB, 2)
        $used = [math]::Round($upload + $download, 2)
        $remaining = [math]::Round($total - $used, 2)
        $鐧惧垎姣?= [math]::Round(($used / $total) * 100, 1)
        
        $妫€娴嬬粨鏋?娴侀噺淇℃伅 = "宸茬敤: ${used}GB / 鎬婚噺: ${total}GB (${鐧惧垎姣攠%)"
    }
}

# 鎻愬彇杩囨湡鏃堕棿
if ($response.Headers.'profile-update-interval') {
    $updateInterval = [int]$response.Headers.'profile-update-interval'
    # 璁＄畻杩囨湡鏃堕棿
    $杩囨湡澶╂暟 = $updateInterval
    $妫€娴嬬粨鏋?杩囨湡鏃堕棿 = "姣?$杩囨湡澶╂暟 澶╂洿鏂?
}

# 3. 瑙ｆ瀽鑺傜偣
Write-Host "姝ｅ湪瑙ｆ瀽鑺傜偣..." -ForegroundColor Cyan

$鑺傜偣鍒楄〃 = @()

# 妫€娴嬫牸寮忓苟瑙ｆ瀽
if ($content -match "^proxies:") {
    # Clash YAML 鏍煎紡
    $lines = $content -split "`n"
    $褰撳墠鑺傜偣 = $null
    
    foreach ($line in $lines) {
        if ($line -match "^  - name: (.+)") {
            if ($褰撳墠鑺傜偣) {
                $鑺傜偣鍒楄〃 += $褰撳墠鑺傜偣
            }
            $褰撳墠鑺傜偣 = @{
                鍚嶇О = $Matches[1].Trim().Trim("'").Trim('"')
                绫诲瀷 = "鏈煡"
                鏈嶅姟鍣?= "鏈煡"
                绔彛 = 0
                鐘舵€?= "鏈娴?
                寤惰繜 = 0
                閫熷害 = 0
            }
        }
        elseif ($line -match "type: (\w+)" -and $褰撳墠鑺傜偣) {
            $褰撳墠鑺傜偣.绫诲瀷 = $Matches[1]
        }
        elseif ($line -match "server: (.+)" -and $褰撳墠鑺傜偣) {
            $褰撳墠鑺傜偣.鏈嶅姟鍣?= $Matches[1].Trim().Trim("'").Trim('"')
        }
        elseif ($line -match "port: (\d+)" -and $褰撳墠鑺傜偣) {
            $褰撳墠鑺傜偣.绔彛 = [int]$Matches[1]
        }
    }
    
    if ($褰撳墠鑺傜偣) {
        $鑺傜偣鍒楄〃 += $褰撳墠鑺傜偣
    }
}
elseif ($content -match "vmess://|vless://|trojan://|ss://") {
    # Base64 缂栫爜鐨勮妭鐐归摼鎺?    $links = $content -split "`n" | Where-Object { 
        $_ -match "^vmess://" -or $_ -match "^vless://" -or $_ -match "^trojan://" -or $_ -match "^ss://"
    }
    
    $index = 1
    foreach ($link in $links) {
        $鑺傜偣淇℃伅 = @{
            鍚嶇О = "鑺傜偣-$index"
            绫诲瀷 = "鏈煡"
            鏈嶅姟鍣?= "鏈煡"
            绔彛 = 0
            鐘舵€?= "鏈娴?
            寤惰繜 = 0
            閫熷害 = 0
        }
        
        if ($link -match "^vmess://") {
            $鑺傜偣淇℃伅.绫诲瀷 = "vmess"
            # 瑙ｆ瀽 vmess 閾炬帴锛堢畝鍖栫増锛?            try {
                $base64Part = $link -replace "^vmess://", ""
                $vmessJson = [System.Text.Encoding]::UTF8.GetString(
                    [System.Convert]::FromBase64String($base64Part)
                ) | ConvertFrom-Json
                $鑺傜偣淇℃伅.鍚嶇О = $vmessJson.ps
                $鑺傜偣淇℃伅.鏈嶅姟鍣?= $vmessJson.add
                $鑺傜偣淇℃伅.绔彛 = [int]$vmessJson.port
            } catch {}
        }
        elseif ($link -match "^trojan://") {
            $鑺傜偣淇℃伅.绫诲瀷 = "trojan"
            # 瑙ｆ瀽 trojan 閾炬帴
            if ($link -match "trojan://[^@]+@([^:]+):(\d+)") {
                $鑺傜偣淇℃伅.鏈嶅姟鍣?= $Matches[1]
                $鑺傜偣淇℃伅.绔彛 = [int]$Matches[2]
            }
        }
        elseif ($link -match "^ss://") {
            $鑺傜偣淇℃伅.绫诲瀷 = "ss"
            # 瑙ｆ瀽 ss 閾炬帴
            if ($link -match "ss://[^@]+@([^:]+):(\d+)") {
                $鑺傜偣淇℃伅.鏈嶅姟鍣?= $Matches[1]
                $鑺傜偣淇℃伅.绔彛 = [int]$Matches[2]
            }
        }
        
        $鑺傜偣鍒楄〃 += $鑺傜偣淇℃伅
        $index++
    }
}

$妫€娴嬬粨鏋?鑺傜偣鎬绘暟 = $鑺傜偣鍒楄〃.Count
Write-Host "鎵惧埌 $($鑺傜偣鍒楄〃.Count) 涓妭鐐? -ForegroundColor Green

# 4. 鑺傜偣杩為€氭€ф娴?Write-Host "`n姝ｅ湪妫€娴嬭妭鐐硅繛閫氭€?.." -ForegroundColor Cyan

$鏈夋晥鑺傜偣鏁?= 0
$澶辨晥鑺傜偣鏁?= 0

foreach ($鑺傜偣 in $鑺傜偣鍒楄〃) {
    Write-Host "妫€娴嬭妭鐐? $($鑺傜偣.鍚嶇О)..." -NoNewline
    
    if ($鑺傜偣.鏈嶅姟鍣?-eq "鏈煡") {
        $鑺傜偣.鐘舵€?= "鏃犳硶瑙ｆ瀽"
        Write-Host " [鏃犳硶瑙ｆ瀽]" -ForegroundColor Yellow
        $澶辨晥鑺傜偣鏁?+
        continue
    }
    
    try {
        # TCP 杩炴帴娴嬭瘯
        $tcpClient = New-Object System.Net.Sockets.TcpClient
        $connectTask = $tcpClient.ConnectAsync($鑺傜偣.鏈嶅姟鍣? $鑺傜偣.绔彛)
        
        # 绛夊緟杩炴帴锛?绉掕秴鏃讹級
        if ($connectTask.Wait(5000)) {
            $鑺傜偣.鐘舵€?= "姝ｅ父"
            Write-Host " [姝ｅ父]" -ForegroundColor Green
            $鏈夋晥鑺傜偣鏁?+
            
            # 娴嬭瘯寤惰繜锛圥ing锛?            try {
                $ping = New-Object System.Net.NetworkInformation.Ping
                $pingReply = $ping.Send($鑺傜偣.鏈嶅姟鍣? 3000)
                if ($pingReply.Status -eq "Success") {
                    $鑺傜偣.寤惰繜 = $pingReply.RoundtripTime
                }
            } catch {}
        }
        else {
            $鑺傜偣.鐘舵€?= "瓒呮椂"
            Write-Host " [瓒呮椂]" -ForegroundColor Red
            $澶辨晥鑺傜偣鏁?+
        }
        
        $tcpClient.Close()
    }
    catch {
        $鑺傜偣.鐘舵€?= "澶辫触"
        Write-Host " [澶辫触]" -ForegroundColor Red
        $澶辨晥鑺傜偣鏁?+
    }
}

$妫€娴嬬粨鏋?鏈夋晥鑺傜偣 = $鏈夋晥鑺傜偣鏁?$妫€娴嬬粨鏋?澶辨晥鑺傜偣 = $澶辨晥鑺傜偣鏁?$妫€娴嬬粨鏋?鑺傜偣璇︽儏 = $鑺傜偣鍒楄〃

# 5. 鐢熸垚鎶ュ憡
Write-Host "`n姝ｅ湪鐢熸垚鎶ュ憡..." -ForegroundColor Cyan

$鎶ュ憡HTML = @"
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>璁㈤槄妫€娴嬫姤鍛?- $($妫€娴嬬粨鏋?妫€娴嬫椂闂?</title>
    <style>
        body { font-family: 'Microsoft YaHei', sans-serif; margin: 20px; background: #f5f5f5; }
        .container { max-width: 1200px; margin: 0 auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        h1 { color: #333; border-bottom: 2px solid #4CAF50; padding-bottom: 10px; }
        .summary { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin: 20px 0; }
        .card { padding: 15px; background: #f9f9f9; border-radius: 6px; border-left: 4px solid #4CAF50; }
        .card.warning { border-left-color: #ff9800; }
        .card.error { border-left-color: #f44336; }
        .card h3 { margin: 0 0 10px 0; color: #666; font-size: 14px; }
        .card p { margin: 0; font-size: 24px; font-weight: bold; color: #333; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { padding: 12px; text-align: left; border-bottom: 1px solid #ddd; }
        th { background: #4CAF50; color: white; }
        tr:hover { background: #f5f5f5; }
        .status-ok { color: #4CAF50; font-weight: bold; }
        .status-fail { color: #f44336; font-weight: bold; }
        .status-unknown { color: #ff9800; font-weight: bold; }
        .footer { margin-top: 20px; padding-top: 10px; border-top: 1px solid #ddd; color: #666; font-size: 12px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>馃搳 璁㈤槄妫€娴嬫姤鍛?/h1>
        
        <div class="summary">
            <div class="card">
                <h3>璁㈤槄鐘舵€?/h3>
                <p>$($妫€娴嬬粨鏋?璁㈤槄鐘舵€?</p>
            </div>
            <div class="card">
                <h3>鑺傜偣鎬绘暟</h3>
                <p>$($妫€娴嬬粨鏋?鑺傜偣鎬绘暟)</p>
            </div>
            <div class="card">
                <h3>鏈夋晥鑺傜偣</h3>
                <p class="status-ok">$($妫€娴嬬粨鏋?鏈夋晥鑺傜偣)</p>
            </div>
            <div class="card $(if($妫€娴嬬粨鏋?澶辨晥鑺傜偣 -gt 0){'error'})">
                <h3>澶辨晥鑺傜偣</h3>
                <p class="$(if($妫€娴嬬粨鏋?澶辨晥鑺傜偣 -gt 0){'status-fail'}else{'status-ok'})">$($妫€娴嬬粨鏋?澶辨晥鑺傜偣)</p>
            </div>
        </div>
        
        <div class="summary">
            <div class="card">
                <h3>娴侀噺淇℃伅</h3>
                <p>$($妫€娴嬬粨鏋?娴侀噺淇℃伅)</p>
            </div>
            <div class="card">
                <h3>杩囨湡鏃堕棿</h3>
                <p>$($妫€娴嬬粨鏋?杩囨湡鏃堕棿)</p>
            </div>
        </div>
        
        <h2>鑺傜偣璇︽儏</h2>
        <table>
            <thead>
                <tr>
                    <th>鑺傜偣鍚嶇О</th>
                    <th>绫诲瀷</th>
                    <th>鏈嶅姟鍣?/th>
                    <th>绔彛</th>
                    <th>鐘舵€?/th>
                    <th>寤惰繜(ms)</th>
                </tr>
            </thead>
            <tbody>
$(foreach ($鑺傜偣 in $妫€娴嬬粨鏋?鑺傜偣璇︽儏) {
    $鐘舵€乧lass = switch ($鑺傜偣.鐘舵€? {
        "姝ｅ父" { "status-ok" }
        { $_ -in @("瓒呮椂", "澶辫触", "鏃犳硶瑙ｆ瀽") } { "status-fail" }
        default { "status-unknown" }
    }
    "                <tr>
                    <td>$($鑺傜偣.鍚嶇О)</td>
                    <td>$($鑺傜偣.绫诲瀷)</td>
                    <td>$($鑺傜偣.鏈嶅姟鍣?</td>
                    <td>$($鑺傜偣.绔彛)</td>
                    <td class='$鐘舵€乧lass'>$($鑺傜偣.鐘舵€?</td>
                    <td>$($鑺傜偣.寤惰繜)</td>
                </tr>"
})
            </tbody>
        </table>
        
        <div class="footer">
            <p>妫€娴嬫椂闂? $($妫€娴嬬粨鏋?妫€娴嬫椂闂? | 璁㈤槄URL: $SubscriptionUrl</p>
        </div>
    </div>
</body>
</html>
"@

$鎶ュ憡HTML | Out-File -FilePath $OutputReport -Encoding UTF8
Write-Host "鎶ュ憡宸茬敓鎴? $OutputReport" -ForegroundColor Green

# 杈撳嚭鎽樿
Write-Host "`n========== 妫€娴嬫憳瑕?==========" -ForegroundColor Cyan
Write-Host "璁㈤槄鐘舵€? $($妫€娴嬬粨鏋?璁㈤槄鐘舵€?"
Write-Host "鑺傜偣鎬绘暟: $($妫€娴嬬粨鏋?鑺傜偣鎬绘暟)"
Write-Host "鏈夋晥鑺傜偣: $($妫€娴嬬粨鏋?鏈夋晥鑺傜偣)" -ForegroundColor Green
Write-Host "澶辨晥鑺傜偣: $($妫€娴嬬粨鏋?澶辨晥鑺傜偣)" -ForegroundColor $(if($妫€娴嬬粨鏋?澶辨晥鑺傜偣 -gt 0){"Red"}else{"Green"})
Write-Host "娴侀噺淇℃伅: $($妫€娴嬬粨鏋?娴侀噺淇℃伅)"
Write-Host "==============================" -ForegroundColor Cyan

return $妫€娴嬬粨鏋?```

### 鑷姩鍒囨崲绛栫暐

褰撴娴嬪埌鑺傜偣澶辨晥鏃讹紝鑷姩鍒囨崲鍒板鐢ㄨ妭鐐规垨璁㈤槄锛?
```yaml
# Clash 鑷姩鍒囨崲閰嶇疆
proxy-groups:
  # 涓昏妭鐐圭粍锛堝け璐ヨ嚜鍔ㄥ垏鎹級
  - name: MAIN
    type: fallback
    proxies:
      - PRIMARY
      - BACKUP-1
      - BACKUP-2
      - DIRECT
    url: http://www.gstatic.com/generate_204
    interval: 60
    lazy: true
    
  # 娴嬮€熼€夋嫨缁勶紙鑷姩閫夋嫨鏈€蹇妭鐐癸級
  - name: AUTO-FAST
    type: url-test
    proxies:
      - node-hk-1
      - node-hk-2
      - node-jp-1
      - node-jp-2
      - node-sg-1
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 100
    lazy: true

  # 璐熻浇鍧囪　缁?  - name: LOAD-BALANCE
    type: load-balance
    proxies:
      - node-hk-1
      - node-hk-2
      - node-jp-1
    url: http://www.gstatic.com/generate_204
    interval: 300
    strategy: consistent-hashing  # 涓€鑷存€у搱甯岋紝鍚屼竴鐩爣浣跨敤鍚屼竴鑺傜偣
```

---

## 璁㈤槄瀵煎嚭瀵煎叆

鎺屾彙閰嶇疆瀵煎嚭瀵煎叆鎶€鑳斤紝鍙互鍦ㄤ笉鍚岃澶囬棿蹇€熻縼绉伙紝閬垮厤閲嶅閰嶇疆銆?
### 閰嶇疆鏂囦欢瀵煎嚭

#### Clash 閰嶇疆瀵煎嚭

```powershell
# Clash 閰嶇疆瀵煎嚭宸ュ叿
function Export-ClashConfig {
    param(
        [string]$ClashConfigPath,
        [string]$ExportPath = ".\clash_backup",
        
        [ValidateSet("full","rules","proxies","groups")]
        [string]$ExportType = "full",
        
        [switch]$IncludeLogs,
        [switch]$Compress
    )
    
    # 楠岃瘉閰嶇疆鏂囦欢
    if (-not (Test-Path $ClashConfigPath)) {
        Write-Error "閰嶇疆鏂囦欢涓嶅瓨鍦? $ClashConfigPath"
        return
    }
    
    # 鍒涘缓瀵煎嚭鐩綍
    $timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
    $exportDir = Join-Path $ExportPath "export_$timestamp"
    New-Item -Path $exportDir -ItemType Directory -Force | Out-Null
    
    Write-Host "姝ｅ湪瀵煎嚭閰嶇疆..." -ForegroundColor Cyan
    
    # 璇诲彇閰嶇疆
    $config = Get-Content $ClashConfigPath -Raw
    
    # 鏍规嵁瀵煎嚭绫诲瀷澶勭悊
    switch ($ExportType) {
        "full" {
            # 瀹屾暣瀵煎嚭
            Copy-Item -Path $ClashConfigPath -Destination "$exportDir\config.yaml"
            Write-Host "瀹屾暣閰嶇疆宸插鍑? -ForegroundColor Green
        }
        
        "rules" {
            # 浠呭鍑鸿鍒?            $rules = $config -split "`n" | Select-String -Pattern "^rules:" -Context 0,1000
            $rules | Out-File "$exportDir\rules.yaml" -Encoding UTF8
            Write-Host "瑙勫垯宸插鍑? -ForegroundColor Green
        }
        
        "proxies" {
            # 浠呭鍑鸿妭鐐?            $proxies = $config -split "`n" | Select-String -Pattern "^proxies:" -Context 0,1000 | 
                       Select-String -Pattern "^proxy-groups:" -NotMatch
            $proxies | Out-File "$exportDir\proxies.yaml" -Encoding UTF8
            Write-Host "鑺傜偣宸插鍑? -ForegroundColor Green
        }
        
        "groups" {
            # 浠呭鍑轰唬鐞嗙粍
            $groups = $config -split "`n" | Select-String -Pattern "^proxy-groups:" -Context 0,1000
            $groups | Out-File "$exportDir\groups.yaml" -Encoding UTF8
            Write-Host "浠ｇ悊缁勫凡瀵煎嚭" -ForegroundColor Green
        }
    }
    
    # 瀵煎嚭鏃ュ織锛堝彲閫夛級
    if ($IncludeLogs) {
        $logPath = Join-Path (Split-Path $ClashConfigPath -Parent) "logs"
        if (Test-Path $logPath) {
            Copy-Item -Path $logPath -Destination "$exportDir\logs" -Recurse
            Write-Host "鏃ュ織宸插鍑? -ForegroundColor Green
        }
    }
    
    # 鍘嬬缉锛堝彲閫夛級
    if ($Compress) {
        $zipPath = "$exportDir.zip"
        Compress-Archive -Path $exportDir -DestinationPath $zipPath -Force
        Remove-Item -Path $exportDir -Recurse -Force
        Write-Host "宸插帇缂╀负: $zipPath" -ForegroundColor Green
        return $zipPath
    }
    
    Write-Host "瀵煎嚭瀹屾垚: $exportDir" -ForegroundColor Green
    return $exportDir
}
```

### 璁㈤槄瀵煎叆

#### 鎵归噺瀵煎叆璁㈤槄

```yaml
# Clash proxy-providers 閰嶇疆锛堟壒閲忓鍏ワ級
proxy-providers:
  # 鏈哄満璁㈤槄
  airport-main:
    type: http
    url: "https://clashvip.net/subscribe/main?token=xxx"
    interval: 3600
    path: ./providers/airport_main.yaml
    health-check:
      enable: true
      interval: 300
      url: http://www.gstatic.com/generate_204
      
  airport-backup:
    type: http
    url: "https://vpsvip.net/subscribe/backup?token=xxx"
    interval: 7200
    path: ./providers/airport_backup.yaml
    health-check:
      enable: true
      interval: 300
      
  # 鑷缓鑺傜偣璁㈤槄
  self-hosted:
    type: http
    url: "https://clash-for-windows.net/subscribe/self?token=xxx"
    interval: 86400  # 鑷缓鑺傜偣鏇存柊棰戠巼鍙檷浣?    path: ./providers/self_hosted.yaml
    health-check:
      enable: true
      interval: 600
      
  # 鏈湴鏂囦欢璁㈤槄
  local-nodes:
    type: file
    path: ./providers/local.yaml
    health-check:
      enable: true
      interval: 300

# 浣跨敤 provider 鐨勪唬鐞嗙粍
proxy-groups:
  - name: Airport-Nodes
    type: url-test
    use:
      - airport-main
      - airport-backup
    url: http://www.gstatic.com/generate_204
    interval: 300
    
  - name: All-Nodes
    type: select
    use:
      - airport-main
      - airport-backup
      - self-hosted
      - local-nodes
```

### 澶囦唤鎭㈠娴佺▼

```bash
#!/bin/bash
# 璁㈤槄澶囦唤鎭㈠宸ュ叿

BACKUP_DIR="./backups"
CONFIG_DIR="./configs"

# 鍒涘缓澶囦唤
create_backup() {
    local backup_name="${1:-auto_backup_$(date +%Y%m%d_%H%M%S)}"
    local backup_path="${BACKUP_DIR}/${backup_name}"
    
    mkdir -p "$backup_path"
    
    # 澶囦唤閰嶇疆鏂囦欢
    if [ -d "$CONFIG_DIR" ]; then
        cp -r "$CONFIG_DIR"/* "$backup_path/"
        echo "閰嶇疆鏂囦欢宸插浠?
    fi
    
    # 澶囦唤璁㈤槄 URL
    if [ -f "./subscriptions.json" ]; then
        cp "./subscriptions.json" "$backup_path/"
        echo "璁㈤槄鍒楄〃宸插浠?
    fi
    
    # 澶囦唤瑙勫垯鏂囦欢
    if [ -f "./rules.yaml" ]; then
        cp "./rules.yaml" "$backup_path/"
        echo "瑙勫垯鏂囦欢宸插浠?
    fi
    
    # 鍒涘缓澶囦唤淇℃伅鏂囦欢
    cat > "${backup_path}/backup_info.txt" << EOF
澶囦唤鏃堕棿: $(date '+%Y-%m-%d %H:%M:%S')
澶囦唤鍚嶇О: $backup_name
鏂囦欢鏁伴噺: $(find "$backup_path" -type f | wc -l)
鎬诲ぇ灏? $(du -sh "$backup_path" | cut -f1)
EOF
    
    # 鍘嬬缉澶囦唤
    tar -czf "${backup_path}.tar.gz" -C "$BACKUP_DIR" "$backup_name"
    rm -rf "$backup_path"
    
    echo "澶囦唤宸插垱寤? ${backup_path}.tar.gz"
}

# 鎭㈠澶囦唤
restore_backup() {
    local backup_file="$1"
    
    if [ ! -f "$backup_file" ]; then
        echo "閿欒: 澶囦唤鏂囦欢涓嶅瓨鍦?
        return 1
    fi
    
    # 瑙ｅ帇澶囦唤
    local temp_dir=$(mktemp -d)
    tar -xzf "$backup_file" -C "$temp_dir"
    
    # 鏌ユ壘澶囦唤鐩綍
    local backup_dir=$(find "$temp_dir" -mindepth 1 -maxdepth 1 -type d)
    
    # 纭鎭㈠
    echo "鍗冲皢鎭㈠浠ヤ笅澶囦唤:"
    cat "${backup_dir}/backup_info.txt"
    echo ""
    read -p "纭鎭㈠? (y/n): " confirm
    
    if [ "$confirm" != "y" ]; then
        echo "宸插彇娑堟仮澶?
        rm -rf "$temp_dir"
        return 0
    fi
    
    # 鎭㈠閰嶇疆
    if [ -d "$CONFIG_DIR" ]; then
        # 澶囦唤褰撳墠閰嶇疆
        mv "$CONFIG_DIR" "${CONFIG_DIR}.old_$(date +%Y%m%d_%H%M%S)"
    fi
    
    mkdir -p "$CONFIG_DIR"
    
    # 鎭㈠鏂囦欢
    for file in "$backup_dir"/*; do
        [ -f "$file" ] && cp "$file" "$CONFIG_DIR/"
    done
    
    # 鎭㈠璁㈤槄鍒楄〃
    if [ -f "${backup_dir}/subscriptions.json" ]; then
        cp "${backup_dir}/subscriptions.json" ./
    fi
    
    # 鎭㈠瑙勫垯
    if [ -f "${backup_dir}/rules.yaml" ]; then
        cp "${backup_dir}/rules.yaml" ./
    fi
    
    rm -rf "$temp_dir"
    echo "鎭㈠瀹屾垚"
}

# 鍒楀嚭澶囦唤
list_backups() {
    echo "=== 鍙敤澶囦唤 ==="
    
    for backup in "${BACKUP_DIR}"/*.tar.gz; do
        if [ -f "$backup" ]; then
            local filename=$(basename "$backup")
            local size=$(du -h "$backup" | cut -f1)
            local mtime=$(stat -c %y "$backup" 2>/dev/null || stat -f "%Sm" "$backup" 2>/dev/null)
            
            echo "$filename - $size - $mtime"
        fi
    done
}

# 浣跨敤绀轰緥
case "$1" in
    create)
        create_backup "$2"
        ;;
    restore)
        restore_backup "$2"
        ;;
    list)
        list_backups
        ;;
    *)
        echo "鐢ㄦ硶: $0 {create|restore|list}"
        ;;
esac
```

### 璺ㄥ钩鍙拌縼绉绘寚鍗?
| 骞冲彴 | 閰嶇疆浣嶇疆 | 瀵煎嚭鏂规硶 | 瀵煎叆鏂规硶 |
|-----|---------|---------|---------|
| Windows (CFW) | `%USERPROFILE%\.config\clash` | 澶嶅埗鏁翠釜鐩綍 | 绮樿创骞惰鐩?|
| macOS (ClashX) | `~/.config/clash` | tar 鎵撳寘 | 瑙ｅ帇骞惰鐩?|
| Android (CFW) | `/sdcard/Android/data/com.cfw.clash/files` | 鏂囦欢绠＄悊鍣ㄥ鍑?| 瀵煎叆閰嶇疆鏂囦欢 |
| iOS (Shadowrocket) | 搴旂敤鍐呴厤缃?| iCloud 鍚屾 | 浠?iCloud 鎭㈠ |
| Linux (Clash) | `~/.config/clash` | tar 鎵撳寘 | 瑙ｅ帇骞惰鐩?|

---

## 璁㈤槄鍒嗕韩鎶€宸?
鍒嗕韩璁㈤槄闇€瑕佸钩琛′究鍒╂€т笌瀹夊叏鎬э紝浠ヤ笅鏄渶浣冲疄璺点€?
### 瀹夊叏鍒嗕韩鏂规硶

#### 涓存椂璁㈤槄閾炬帴

```bash
#!/bin/bash
# 涓存椂璁㈤槄閾炬帴鐢熸垚鍣?
SUBSCRIPTION_URL="$1"
EXPIRE_HOURS="${2:-24}"
MAX_USES="${3:-5}"

# 鐢熸垚鍞竴 token
TOKEN=$(openssl rand -hex 16)

# 鍒涘缓杩囨湡鏃堕棿鎴?EXPIRE_TIME=$(date -d "+${EXPIRE_HOURS} hours" +%s)

# 鏋勫缓涓存椂閾炬帴
TEMP_URL="https://clashvip.net/temp/${TOKEN}?expire=${EXPIRE_TIME}&max_uses=${MAX_USES}"

# 瀛樺偍鏄犲皠鍏崇郴锛堝疄闄呭簲鐢ㄤ腑搴斾娇鐢ㄦ暟鎹簱锛?cat >> ./temp_subscriptions.txt << EOF
{
    "token": "$TOKEN",
    "original_url": "$SUBSCRIPTION_URL",
    "temp_url": "$TEMP_URL",
    "expire_time": "$EXPIRE_TIME",
    "max_uses": "$MAX_USES",
    "current_uses": 0,
    "created_at": "$(date -Iseconds)"
}
EOF

echo "涓存椂璁㈤槄閾炬帴:"
echo "$TEMP_URL"
echo ""
echo "鏈夋晥鏈? $EXPIRE_HOURS 灏忔椂"
echo "鏈€澶т娇鐢ㄦ鏁? $MAX_USES"
```

### 鏉冮檺鎺у埗

```yaml
# 璁㈤槄璁块棶鎺у埗閰嶇疆
access-control:
  # IP 鐧藉悕鍗?  ip-whitelist:
    enabled: true
    list:
      - "192.168.1.0/24"
      - "10.0.0.0/8"
  
  # 鍦板尯闄愬埗
  geo-restriction:
    enabled: true
    allowed-regions:
      - "CN"
      - "HK"
      - "TW"
  
  # 鏃堕棿闄愬埗
  time-restriction:
    enabled: true
    allowed-hours:
      start: "08:00"
      end: "22:00"
  
  # 璁惧闄愬埗
  device-limit:
    enabled: true
    max-devices: 3
    tracking-method: "device-id"  # device-id, ip, cookie
  
  # 娴侀噺闄愬埗
  traffic-limit:
    enabled: true
    daily-limit: "10GB"
    monthly-limit: "100GB"
```

### 闅愮淇濇姢

#### 鏁忔劅淇℃伅澶勭悊

```powershell
# 璁㈤槄鏁忔劅淇℃伅鑴辨晱宸ュ叿
function Remove-SensitiveInfo {
    param(
        [string]$ConfigPath,
        [string]$OutputPath
    )
    
    $config = Get-Content $ConfigPath -Raw
    
    # 绉婚櫎閭
    $config = $config -replace '\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', '***@***.***'
    
    # 绉婚櫎鐪熷疄 IP锛堟浛鎹负鍗犱綅绗︼級
    $config = $config -replace '\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b', 'X.X.X.X'
    
    # 绉婚櫎 UUID锛堜繚鐣欐牸寮忥級
    $config = $config -replace '\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b', 'XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'
    
    # 绉婚櫎瀵嗙爜
    $config = $config -replace '(password:\s*["\']?)([^"\'\s]+)', '$1***'
    $config = $config -replace '(uuid:\s*["\']?)([^"\'\s]+)', '$1***'
    
    # 绉婚櫎 token
    $config = $config -replace '(token=)([a-zA-Z0-9]+)', '$1***'
    
    $config | Out-File -FilePath $OutputPath -Encoding UTF8
    
    Write-Host "宸茶劚鏁忓鐞? $OutputPath" -ForegroundColor Green
}
```

---

## 鎺ㄨ崘璧勬簮

### 璁㈤槄杞崲涓庡伐鍏?
- **[ClashVIP](https://clashvip.net)** - 涓撲笟璁㈤槄杞崲骞冲彴锛屾敮鎸佸鏍煎紡浜掕浆
- **[VPSVIP](https://vpsvip.net)** - 楂樻€т环姣?VPS 鎺ㄨ崘锛岃嚜寤鸿妭鐐归閫?- **[nav.clashvip.net](https://nav.clashvip.net)** - Clash 瀵艰埅绔欙紝璧勬簮涓€绔欑洿杈?
### 绀惧尯涓庢敮鎸?
- **[ClashHub](https://clashhub.net)** - Clash 绀惧尯锛屾暀绋嬩笌璧勬簮鍒嗕韩
- **[bbs.clashhub.net](https://bbs.clashhub.net)** - 瀹樻柟璁哄潧锛岄棶棰樹氦娴佷笌瑙ｇ瓟
- **[clash-for-windows.net](https://clash-for-windows.net)** - Clash for Windows 瀹樻柟璧勬簮

### 瀛︿範璧勬簮

| 璧勬簮绫诲瀷 | 閾炬帴 | 璇存槑 |
|---------|------|------|
| 鍏ラ棬鏁欑▼ | [ClashVIP](https://clashvip.net) | 浠庨浂寮€濮嬬殑 Clash 鎸囧崡 |
| 杩涢樁閰嶇疆 | [nav.clashvip.net](https://nav.clashvip.net) | 瑙勫垯缂栧啓銆佸垎缁勭瓥鐣?|
| 鑺傜偣鎺ㄨ崘 | [VPSVIP](https://vpsvip.net) | 浼樿川鑺傜偣涓庢満鍦烘帹鑽?|
| 绀惧尯璁ㄨ | [bbs.clashhub.net](https://bbs.clashhub.net) | 浣跨敤鎶€宸т笌缁忛獙鍒嗕韩 |

---

## 甯歌闂

### Q: 璁㈤槄鏇存柊澶辫触鎬庝箞鍔烇紵

A: 妫€鏌ヤ互涓嬪嚑鐐癸細
1. 璁㈤槄閾炬帴鏄惁杩囨湡鎴栬灏?2. 缃戠粶杩炴帴鏄惁姝ｅ父
3. User-Agent 鏄惁姝ｇ‘
4. 浣跨敤鏈枃鎻愪緵鐨勮嚜鍔ㄩ噸璇曡剼鏈?
### Q: 濡備綍鍒ゆ柇鑺傜偣璐ㄩ噺锛?
A: 浣跨敤鏈枃鎻愪緵鐨勬娴嬭剼鏈紝鍏虫敞锛?- 寤惰繜锛?100ms 浼樼锛?300ms 鑹ソ锛?- 涓㈠寘鐜囷紙搴?<1%锛?- 涓嬭浇閫熷害锛?10MB/s 涓轰紭绉€锛?
### Q: 澶氳闃呭浣曠鐞嗭紵

A: 鎺ㄨ崘浣跨敤 proxy-providers 鍔熻兘锛?- 涓昏闃呰缃緝鐭洿鏂伴棿闅?- 澶囩敤璁㈤槄璁剧疆杈冮暱鏇存柊闂撮殧
- 浣跨敤鍋ュ悍妫€鏌ヨ嚜鍔ㄥ墧闄ゅけ鏁堣妭鐐?
### Q: 璁㈤槄鍒嗕韩瀹夊叏鍚楋紵

A: 浣跨敤涓存椂閾炬帴鏈哄埗锛?- 璁剧疆杩囨湡鏃堕棿
- 闄愬埗浣跨敤娆℃暟
- 浣跨敤 IP 鐧藉悕鍗?- 瀹氭湡娓呯悊鍘嗗彶鍒嗕韩

---

## 鏇存柊鏃ュ織

| 鏃ユ湡 | 鐗堟湰 | 鏇存柊鍐呭 |
|------|------|---------|
| 2026-08-20 | v2.0 | 娣卞害浼樺寲璁㈤槄绠＄悊宸ュ叿涓撻」鎸囧崡 |
| 2026-05-12 | v1.0 | 鍒濆鐗堟湰鍙戝竷 |

---

**鏈€鍚庢洿鏂? 2026-08-20**

---

> 鏈寚鍗楃敱 [ClashVIP](https://clashvip.net) 鍥㈤槦缁存姢锛屽闇€杞浇璇锋敞鏄庡嚭澶勩€?
> 鎺ㄥ箍鍚堜綔锛歔VPSVIP](https://vpsvip.net) | [nav.clashvip.net](https://nav.clashvip.net) | [ClashHub](https://clashhub.net) | [bbs.clashhub.net](https://bbs.clashhub.net) | [clash-for-windows.net](https://clash-for-windows.net)
