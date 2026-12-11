# Has JDE Been Watered Down as Chinese Authors Publish More?


The Journal of Development Economics is seen back home as **the gatekeeper of the field's top journals**[^1]. Lately the Chinese clickbait WeChat accounts have been churning out one shock headline after another😂: "A PhD from XX University publishes in JDE," "What a brilliant idea, a Chinese JDE paper!" "Record broken! First JDE paper from a non-elite university!"...

And with that came the questioning of JDE:
- [Is JDE becoming a "water journal"? The academic controversy behind the explosive growth of Chinese scholars](https://mp.weixin.qq.com/s/G-1ZGU4PaGb8OfCWElU3sA)
- [Who says JDE got watered down just because it has more Chinese scholars?](https://mp.weixin.qq.com/s/BYNkMRWUj2BJRrs2-W-87g)
- [What do you make of the claim that "the top economics journal JDE got watered down because of all the Chinese scholars"? - Zhihu](https://www.zhihu.com/question/1989639656791308129/answer/1990710636410339571)

![Chinese publications in JDE and the objections](/img/jde.zh-cn-1796953243173.webp)

So is this survivorship bias in the media hype, or is there something to it? Let's look at the stylized facts in the data.

JDE is published by Elsevier, and in 2019 the publisher began requiring its journals to disclose whether data are public, so I scraped JDE's data from 2019 to 2026. Once I had the full set of DOIs, I used OpenAlex [^3] to fill in author information (including nationality) and citation counts. Scraping titles and abstracts also let me identify which countries the research data came from: China, non-China, cross-country data, or theoretical models with no data at all.

The final sample covers **volumes 136-185**, **2019-2027**, a total of **1243 papers**[^2].

## Did JDE water itself down?

![JDE's publishing expansion](/img/jde.zh-cn-1796959802310.webp)

JDE doesn't have a fixed number of papers per volume, so going from single digits to 80 is perfectly normal.

But starting in 2026, JDE really opened the floodgates. That's also the year Chinese authors pulled off a JDE hat-trick and a brace [^5].

{{< admonition type=question  title="JDE's submission fee policy" open=false >}}

In 2026, JDE began charging a submission fee of $50, with waivers for students and low- and middle-income countries.

{{< /admonition >}}

## By the numbers: are Chinese authors publishing more?

### Chinese data
![Share of papers using Chinese data](/img/jde.zh-cn-1796954406468.webp)
By publication counts, Chinese data are clearly in a league of their own at the top. You can also see that JDE has always been a top development economics journal. Its focus is development problems, so the data come mostly from developing countries like India, Brazil, Kenya, and Indonesia. As the largest developing country, China's position at the top is no surprise.

{{< admonition type=note  title="Was JDE overrated from the start?" open=false >}}

My take:

I've always thought JDE is slightly overrated because development economics is defined so broadly. In any discipline, the most famous journal is usually the general-interest one within that field, like Nature, Science, PNAS, AER...

Law and economics, labor economics, urban economics, behavioral economics, and environmental economics have more distinctive styles and objects of study, and tend to be praised only within their own circles (e.g. JEEM); a general journal gets far more recognition than a subfield one. Development economics, because of the complexity and breadth of its subject matter, is practically half a general-interest journal.

A joke about economics subfields:

If you don't know which subfield your research belongs to, you can basically say you work in development economics😆.
{{< /admonition >}}

Brazil, India, and China have both randomized interventions and statistical data, and empirical work based on statistics tends to outnumber randomized interventions; in smaller countries like Kenya and Uganda, JDE papers are mostly randomized interventions.
![Time trend of Chinese data in JDE](/img/jde.zh-cn-1796956192196.webp)
On the time trend, Chinese data are definitely increasing. But I seem to have spotted a strange quarterly cycle. Does JDE do a year-end rush on China topics too?😂

In 2019 Chinese data were just 7.9%; by 2026 they had reached 22.3%. The latest 2027 issues seem higher still, but since publication isn't complete, I've left them out of the count for now.

![Submission shares by JDE author affiliation](/img/jde.zh-cn-1796964284821.webp)

David McKenzie at the World Bank has published JDE's submission shares by institution. **China's share of submissions is rising too**, and in 2026 it ranked first (data source: [David McKenzie](https://blogs.worldbank.org/en/impactevaluations/the-state-of-development-journals-2026--more-than-16-000-submiss?utm_source=chatgpt.com)). In fact, the growth of Chinese publications in JDE has slowed relative to the growth in submissions.

Among "Other Asia," **India's** growth is also impossible to ignore.
### Chinese universities

![Chinese, US, and Chinese–US collaborative universities compared](/img/jde.zh-cn-1796956120820.webp)
In practice, virtually every economics journal is dominated by **US universities**.[^4] US-based authors account for roughly half of all JDE papers! China is really just catching up to the US. The share of Chinese authors has roughly doubled, from under 10% to around 20% today.

## Data: do Chinese authors disclose their research data?

Data disclosure basically falls into three tiers:

- Provide a replication package or replication repository
- Provide on request
- State that they don't have permission to share
### Disclosure by data type

![Overall data disclosure](/img/jde.zh-cn-1796958458173.webp)

![Disclosure of Chinese data](/img/jde.zh-cn-1796956397747.webp)
One unfortunate fact, though, is that Chinese data are far less likely to be made public than non-Chinese data. Studies with a replication package are much rarer than for non-Chinese data. That may come down to research paradigms: replication packages are far more common for randomized interventions than for non-randomized empirical work.


### Disclosure by author type

![Overall data disclosure](/img/jde.zh-cn-1796958410372.webp)

![Chinese and US authors](/img/jde.zh-cn-1796956713077.webp)
**Replication package** rates: China < Chinese–US collaboration < US.

## Quality: citation differences between Chinese and US authors

### Author affiliation and citation counts

![Citations by author affiliation](/img/jde.zh-cn-1796957002548.webp)
Before 2023, US authors were cited significantly more than Chinese authors. After 2023, the gap between Chinese and US authors within a given volume gradually narrows, and Chinese authors even overtake US authors in average citations. Chinese and US authors are both cited significantly more than authors from other countries, and Chinese–US collaboration shows a 1+1>2 effect.

### Data disclosure and citations

![Matrix: data type and citations](/img/jde.zh-cn-1796957237738.webp)
An **interesting finding**:

- On average, the less public the data, the higher the citation count. **US institutions are especially prone to this.** In fact, the US has already been through the whole p-hacking routine.
- China is different, though: its relationship is U-shaped. Chinese authors don't share data easily, but once they do (very few studies have a replication package), the paper is more likely to be influential.

That result is a little thought-provoking😌.



[^1]: In China, publishing in JDE is basically like publishing in Economic Research (Jingji Yanjiu). The gatekeeper of the top tier in economics is often taken to be CER (China Economic Review).
[^2]: Publishing is getting more cutthroat these days, and JDE's advance online slots are already booked 3 to 4 months out.
[^3]: Long live open source in Innovation Economics research😍
[^4]: US scholars have access to Chinese data that's more complete than what Chinese scholars have, which feels a bit ironic👿.
[^5]: The efficiency gains from AI are already starting to challenge publishers and the academic review system.


---

> Author: [滑翔闪](https://github.com/hzp2333/hzp2333.github.io)  
> URL: https://blog.huaxiangshan.com/en/posts/jde_w/  

