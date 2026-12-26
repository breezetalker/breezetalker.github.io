---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

# 📝 Notes

|Keyword|Contents|
|-|-|
|AC voltage and frequency|(1) [List of Worldwide AC Voltages and Frequencies](https://www.school-for-champions.com/science/ac_world_volt_freq_list.htm#.Y8tQrnZBw2w)  ([PDF version](https://www.oaktreeproducts.com/img/product/description/List%20of%20Worldwide%20AC%20Voltages.pdf)) <br> (2) [List of Voltages \& Frequencies (Hz) Around the World](https://www.generatorsource.com/Voltages_and_Hz_by_Country.aspx)|
|Barcode foramt|- Code 39 (Regular/Normal) DOESNOT support lowercase letters and \* <br> - [Code 39 Full ASCII](https://barcodeguide.seagullscientific.com/Content/Symbologies/Code_39_Full_ASCII.htm#:~:text=The%20Code%2039%20-%20Full%20ASCII%20symbology%20is,be%20configured%20to%20perform%20Full%20ASCII%20character%20translations.) supports full 128 ASCII characters|
|- ISO/IEC -|ISO 10993, Biocompatibility? <br> <u>ISO 13485</u>, MD Quality Mgmt Systems医疗器械质量管理体系==国标GB/T42061从医药行标YY/T0287升级而来 <br> <u>ISO 14971</u>, Risk Management <br> ISO 15223, Symbols to be used <br> ISO 20417, Information to be supplied <br> IEC 62304, SW life-cycle process <br> IEC 62366, Usability engineering <br>|
|pacemaker|起搏器的功能类型（PM普通起搏器。ICD植入型心律转复除颤器，高级起搏器的一种） <br> - 心房按需（AAI）型：电极置于心房。VVIR型频率自适应 <br> - 心室按需（VVI）型：电极置于心室。AAIR型频率自适应 <br> - 双腔（DDD）起搏器：心房和心室都放置电极。DDDR型频率自适应 <br> - 三腔（CRT）起搏器。|
|Search NMPA/FDA|- [NMPA search](https://www.nmpa.gov.cn/datasearch/home-index.html#category=ylqx), 输入注册证编号/公司名 <br> - [FDA search](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfRL/rl.cfm) e.g. Proprietary Name:"SE-1200", Product Code:"DPS", Establishment Type:"Manufacturer" <br> - CE拿证只能看手册里有没有EC REP标识|
|Search Clinical Trial|- 中国临床试验: [药物临床试验登记与信息公示平台](http://www.chinadrugtrials.org.cn/index.html) > 高级查询 > 输入登记号(例如"CTR20221099") <br> - 全球临床试验: [U.S. National Library of Medicine](https://clinicaltrials.gov/) (ref. [知乎](https://zhuanlan.zhihu.com/p/86874330))|
|Sensitivity, PPV|- Sensitivity=TP/(TP+FN) <u>敏感性</u>：真病人中能检出有病的人的比例 <br> - Precision or PPV=TP/(TP+FP) 精确度：检出阳性病人中有多少真病人 <br> - Specificity=TN/(TN+FP) <u>特异性</u>：没病人中能检出没病的人即阴性病人的比例 [(公式)](https://geekymedics.com/sensitivity-specificity-ppv-and-npv/) <br> - Accuracy=(TP+TN)/(TP+TN+FP+FN) 准确率：整体无论正负预测都包含的准确率|
|Time AM/PM|12-hour clock should be 1-12 for both AM and PM. PM starts at noon. <br> eg. <u>12:33:45AM is 00:33:45 (midnight)</u>; 12:33:45PM is 12:33:45 (noon)|
|WLAN Country Code|[WiFi Country Code](https://gitlab.com/recalbox/github/recalbox-os/-/wikis/Wifi%20country%20code%20%28EN%29);  [WLAN Fequency Bands \& Channels](https://www.cablefree.net/wirelesstechnology/wireless-lan/wlan-frequency-bands-channels/)|
|- 心电专题 -|• 胸痛中心用18导，卒中中心用动态。 <br> • 12导联ECG原始计算公式: I=LA-RA, II=LL-RA, III=II-I;  aVL=LA-(RA+LL)/2, aVF=LL-(RA+LA)/2, aVR=RA-(LA+LL)/2; <br>  Vw=(LA+LL+RA)/3, V1..V6=V1..V6-Vw <br> • RA输入做参考电极(看作0电平)的输出导联计算公式: <br> I, II, III=II-I; aVR=-(I+II)/2, aVL=I-II/2, aVF=II-I/2, <br> V1..V6=V1..V6-(I+II)/3. <br> • Measurements: <br> PA: P wave peak amplitude. \& PPA: P' (P prime) wave peak ampl. <br> QA: Q wave peak ampl. \& QD: Q wave length in ms. The finish point is the intersection point with baseline. <br> RA: R wave peak ampl. \& RD: R wave length in ms. The finish point is the end of QRS wave. <br> SA: S wave peak ampl. \& SD: S wave length in ms. <br> RPA: R' wave peak ampl. \& RPD: R' wave length in ms. <br> SPA: S' wave peak ampl. \& STJ: ST start point ampl.(end of QRS wave) <br> STM: ST wave middle point ampl.(STJ point + RR/16. RR=60000/HR) \& STE: ST wave end point ampl.(STJ point + RR/8) <br> TA: T wave peak ampl. \& TPA: T' wave peak ampl. <br>|
|- Classification分类判定 -|• SW Unit Class A/B/C判定：Risk Cause的Severity是Critical及以上->Class C，Severity是Serious或Minor->Class B，没有Risk link的->Class A。 <br> • SUT Critical task判定：UFMEA中关联的Risk Cause的Severity是Serious及以上的. <br> • EC Part判定：关联Cause的Pre Risk Level是RMR及以上的Cause mitigation追溯到的HW Part. <br>|

