<h1 align="center"> ✈️基于mihomo内核代理程序<br> <br>Yaml配置模板</h1>

---

<p align="center"><b>探讨用于Windows Clash Verge、ASUS MerlinClash、OpenWrt Nikki、OpenClash、ClashMate等mihomo内核代理程序的yaml配置模板</b></p>
<p align="center"><b>🐜持续漏网之鱼🐟的维护补录，定制个人需求🐜</b></p>

---
* [📌 前言](#-前言)
* [🚫 关于广告拦截](#-关于广告拦截)
* [⚡ Mihomo通用yaml模板](#-Mihomo通用yaml模板)
* [⚓ 特殊设置](#-特殊设置)

---
## 📌 前言

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;基于mihomo内核的代理程序如ClashVerge、MerlinClash、OpenClash、Nikki、ClashMate等，在不同的硬件和网络环境各有优劣，有稳定的旁路由（一般为7×24小时开机的独立旁路由），使用OpenClash、Nikki等比较稳定；如果旁路由的宿主机需经常开关机，那部署在主路由上比较合适（如Merlinclash等）；科学上网需求不大的，在终端安装类似Clash Verge的代理程序，随用随开。家庭网络遵循简单好用即可，例如仅一台硬路由上安装科学插件也能满足家庭科学上网需求，在折腾科学上网时也不会影响全家的正常上网。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; yaml配置文件通用性较强，适用于各种mihomo代理程序，导入即用；到底什么配置文件才好用？很多大佬的配置教程，他们用的机场本身质量就非常好，怎么选节点都好用，同一配置模板当换成质量相对不稳定的机场时就不好用了，往往在实际使用中，ping的高低并不等于连接速率，有时选择ping低的节点，却十分卡顿，可尝试多节点并发访问，选择到连接速率最高节点概率将大幅度增加。另一方面，个人上网习惯不同，有些小众网站分流，对于有的人是却是主要分流，所以只有适合自己的配置才是最好的配置，本仓的配置文件尽可能阐明功能原理，可按需求自行修订；通过在merlinclash、openclash、nikki、clashverge测试，特别是在主路由环境下的merlinclash  、旁路由环境下的openclash和nikki ，采用了两个廉价机场测试，十分稳定，**${\color{red}\text{可实现长期免维护}}$**。

> [!NOTE]
> #### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;本仓仅提供基于Mihomo的配置文件示例，OpenClash、Nikki、Merlinclash等代理程序的安装和设置可自行查阅[相关教程](https://github.com/wybzsngw/router-vpn/blob/3a851e8e13cfdd88b6b8412b020c8de1ac068b48)，需一定科学网络配置基础才能上手。另外[HenryChiao/MIHOMO_YAMLS](https://github.com/gogyt/MIHOMO_YAMLS/tree/main/THEYAMLS/General_Config)项目收集了全网相对典型的yaml和ini订阅配置模板，可集思广益参考借鉴。

---
## 🚫 关于广告拦截
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 在代理程序中设置广告拦截仅仅是顺带功能，可设置简单的规则拦截，其他复杂拦截功能尽量不要放置在代理程序中，在终端安装例如AdGuard插件效果远远好于诸如OpenClash的广告拦截效果，还是遵循分工明确的原则，代理程序就主要干分流和代理的事。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 试用过[anti-AD](https://github.com/privacy-protection-tools/anti-AD)、[adblock](https://github.com/217heidai/adblockfilters)、[AWAvenue](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)、[GEOSITE,category-ads-all](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/category-ads-all.list)等广告过滤列表，其中anti-AD、adblock是比较全面的广告列表，AWAvenue(秋风)、GEOSIET,category-ads-all是轻量化的广告列表，可相互搭配使用。adblock有近20万条拦截规则，拦截率可达惊人的50%以上，anti-AD也有十多万条规则，拦截率也很高，但网评有误杀情况，当然，这跟个人上网习惯有关，推荐单独使用adblock，以及AWAvenue、category-ads-all搭配使用。硬件扛不住的，就用轻量化，或不用拦截规则，在华硕BE86U上测试，adblock能轻松运行，X86上就更没问题了。本配置采用的广告规则[Ads](https://github.com/gogyt/Mihomo/blob/main/rule/Ads.list)是TG-Twilight/AWAvenue(秋风)、MetaCubeX/category-ads-all、217heidai/adblockmihomolite合并、去重转换而来，约一万多条规则，相对适中。

---

## ⚡ Mihomo通用yaml模板
#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;配置模板适用于Mihomo内核的代理程序，如OpenClash、Nikki、Merlinclash、Clash Verge等，可直接导入模板使用或稍加改动即可。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;✔️ 配置模板最多采用了五层策略架构，层次功能分明，故转层负责检测和确保地区节点可用，地区策略层负责节点选择的形式，节点选择方式有均衡、自动、smart、手动，所有故障转移均不直接选择最底层节点，而是地区策略组之间故障转移，如：故转手动→全球手动→地区策略→负载均衡or自动（或smart）or手动→机场节点，“全球手动”可自定义选择喜欢的地区策略或单一节点，当"全球手动"的节点失联时，自动切换至可用节点，闲时几乎不产生代理流量，**${\color{red}\text{并支持仅内核裸跑}}$**，响应迅速，可实现无感内外网和长时免维护。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;✔️ 规则数据来源主要是[MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo)规则数据库，MetaCubeX的规则一个是采用mihomo内置GEOSITE和GEOIP数据库，另一个是采用的MetaCubeX实时更新的GEO数据库，还有其他少量的数据库，如广告、直连冷门域名、fakeip-filter等数据。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;✔️ 各种配置大同小异，Pro配置模板可实现指定机场出站，并采用了多元故转默认地区节点，当首选地区策略全部节点断连时，自动切换至下一可用地区策略，实现更为稳定的网络体验。Beta版本是Pro版本的魔改测试版，采用双地区策略组，增加负载均衡粘性会话，地区故障转移优先级为： `地区策略¹` ＞ ` 地区策略² ` ＞ `全球手动` ＞ `全球自动`，当`地区策略¹`断连时，自动跳转至`地区策略²`，当`地区策略²`断连时，自动跳转至`全球手动`节点，当`全球手动`断连时，自动跳转至`全球自动`兜底，目的是即便部分地区节点断连时也可免维护不失联。对于诸如Gemini需IP校验的网站，`地区策略¹`可选取地区粘滞或指定具体节点，`地区策略²`选取`地区自动`，确保节点IP固定，以免被IP校验而无法连通。对于诸如YouTube等支持多节点并发访问的流媒体网站，`地区策略¹`可选取`地区负载均衡轮询`，`地区策略²`选择`地区自动`，可提升高速节点的握手几率与网速，还能多节能并发叠加网速。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;✔️ 系统上线后按自己需求选择好分流策略即可使用，控制面板中各个策略和节点连通性是否绿色的其实无关紧要，不用强迫症的不停点击测试连通性，系统会根据相关规则设定去判定节点的选择。

<div align="center">


| <div align="center">☑️</div> | <div align="center">🧮配置文件</div> | <div align="center">🔽策略组</div> | <div align="center">⏬节点组</div> | <div align="center">📝规则集</div> | <div align="center">📑特点</div> |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <div align="center">**1**</div> | [**Rule.yaml**](yaml/Rule.yaml) | <div align="center">34</div> | <div align="center">34</div> | <div align="center">51</div> | 常规分流，多机场混合出站 |
| <div align="center">**2**</div> | [**RulePro.yaml**](yaml/RulePro.yaml) | <div align="center">56</div> | <div align="center">74</div> | <div align="center">62</div> | 多机场**混合**或**自定义**出站，**${\color{orange}\text{ 多元默认故转 }}$** |
| <div align="center">**3**</div> | [**RuleBeta.yaml**](yaml/RuleBeta.yaml) | <div align="center">67</div> | <div align="center">110</div> | <div align="center">64</div> | Rule BETA测试版 |
| <div align="center">**4**</div> | [**GeoBeta.yaml**](yaml/GeoBeta.yaml) | <div align="center">62</div> | <div align="center">98</div> | <div align="center">64</div> | Geo BETA测试版 |
| <div align="center">**5**</div> | [**RuleLite.yaml**](yaml/RuleLite.yaml) | <div align="center">14</div> | <div align="center">34</div> | <div align="center">32</div> | 极简分流，多机场混合出站
| <div align="center">**6**</div> | [**RuleLitePro.yaml**](yaml/RuleLitePro.yaml) | <div align="center">14</div> | <div align="center">50</div> | <div align="center">32</div> | 极简分流，多机场**自定义**出站 |
| <div align="center">**7**</div> | [**RuleSmart.yaml**](yaml/RuleSmart) | <div align="center">54</div> | <div align="center">34</div> | <div align="center">63</div> | 适配Smart核心，多机场混合出站 |
</div>

---

## ⚓ 特殊设置
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在家庭网络中，常常有部分设备不需要科学代理，旁路由比较好设置，只需让需要代理设备的网关指向旁路由，不需代理的默认指向主路由即可；但也有设备仅少量代理需求，其余不走科学代理。特别是主路由比较特殊，既要少量代理，又要大部分直连，比如NAS仅需要docker镜像库、Emby海报刮削等少量科学代理，其余都走直连的情况，可以利用规则先后顺序正则匹配的特点来实现部分代理的要求，按先后顺序匹配指令，如果上位规则没有匹配上，则匹配下一项规则。根据这一特点，先将这类设备IP 与MAC地址绑定，以及设置主路由DHCP范围（即不代理的IP范围），再将不需代理的设备IP匹配走直连，其次让部分需要代理的设备IP 匹配Proxy规则，最后让部分需要代理的设备IP匹配走直连，将其放置在规则集的最前端即可。以下规则示例抛砖引玉：

<details>

<summary><strong>📌  示例</strong></summary>

```
rules:

# DHCP为192.168.1.101 ~ 199 的所有设备走直连，即使访客连入网络也不会走代理
- SRC-IP-CIDR,192.168.1.101/32,DIRECT,no-resolve
- SRC-IP-CIDR,192.168.1.102/31,DIRECT,no-resolve
- SRC-IP-CIDR,192.168.1.104/30,DIRECT,no-resolve
- SRC-IP-CIDR,192.168.1.108/30,DIRECT,no-resolve
- SRC-IP-CIDR,192.168.1.112/28,DIRECT,no-resolve
- SRC-IP-CIDR,192.168.1.128/26,DIRECT,no-resolve
- SRC-IP-CIDR,192.168.1.192/29,DIRECT,no-resolve

# 内网MAC绑定设备192.168.1.88所有链接走直连，设备192.168.1.98及::abcd:1234:efgh:5678/64部分链接走代理（My_Proxy），其余走直连
- SRC-IP-CIDR,192.168.1.88/32,DIRECT,no-resolve
- RULE-SET,My_Proxy,默认代理
- SRC-IP-CIDR,192.168.1.98/32,DIRECT,no-resolve
- SRC-IP-SUFFIX,::abcd:1234:efgh:5678/64,DIRECT,no-resolve  # 某内网设备通过IPV6地址实现部分代理其余直连，由于路由器重启后IPV6前四段会变化，但后四段是根据MAC地址生成的，匹配后缀即可
......

```
</details>
                     
---

## 🔯 关于控制面板
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;推荐使用Zashboard控制面板插件，由于配置中隐藏了较多不常用策略组，所以在控制面板中不会显示，但可以通过Zashboard控制面板中各显示的策略组查看和操作隐藏的策略组和节点组，如下图：
[查看大图](https://raw.githubusercontent.com/gogyt/Qure/refs/heads/master/IconSet/zashboard.png)<br>
![Image text](https://raw.githubusercontent.com/gogyt/Qure/refs/heads/master/IconSet/zashboard.png)<br>

---

> [!WARNING]
> #### 免责申明
> 本仓涉及的脚本代码仅用于学习研究与探讨，且不能保证其准确性、完整性和有效性，请根据情况自行判断；勿将本仓的任何内容用于商业或非法目的，禁止任何形式的转载或发布至中国大陆境内的任何公共平台，请严格遵守相关法律法规，下载后请在24小时内删除，否则后果自负。

---

  
> [!TIP]
> **个人水平有限，难免有误，敬请谅解；如果配置对您有帮助，劳驾顺手点亮右上角的 ⭐ Star 支持一下！有更好的建议，欢迎[Issues](https://github.com/gogyt/Mihomo/issues)交流。**
> 

---
