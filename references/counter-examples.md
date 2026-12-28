# 反例

这些是实际测试中出现的问题，用来对照诊断。**不要作为风格参考。**

| 场景 | 原照片 | 结果 | 问题 | 对应修正句 |
|---|---|---|---|---|
| 石像群与红叶 | [原图](../assets/counter-examples/stone-statues-photo.jpg) | [结果](../assets/counter-examples/stone-statues-line.jpg) | 几乎每尊石像都细画，没有视觉中心 | 除视觉中心外，删掉一半的线条 |
| 拱门与雕像 | [原图](../assets/counter-examples/hollywood-gazebo-photo.jpg) | [结果](../assets/counter-examples/hollywood-gazebo-line.jpg) | 塔上文字变成乱线 | 去掉所有文字，招牌只留外框 |
| 水边小屋 | [原图](../assets/counter-examples/waterside-house-photo.jpg) | [结果](../assets/counter-examples/waterside-house-line.jpg) | 墙面、木桩有排线和纹理，画得太满 | 去掉所有排线和阴影，只保留轮廓线 |
| 五重塔 | [原图](../assets/counter-examples/pagoda-photo.jpg) | [结果](../assets/counter-examples/pagoda-line.jpg) | 树冠和瓦片用了大量装饰性卷线，照片里没有 | 合并轮廓，用更长的线，少画内部结构 |

这几张也有可取之处：石像群的叶子、拱门用一棵棕榈代表一排、小屋的远山长线、五重塔以塔为中心。问题集中在上表所列的部分。
