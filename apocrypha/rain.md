# Rain on Demand · 求雨记

## 1 · Microservices / 微服务

God originally shipped the universe as a monolith. One call to `rain()` took care of the clouds, thunder, lightning and water. Then an architect pointed out that you shouldn’t have to redeploy the entire universe just to change the volume of the thunder.

Now all four teams deploy independently.

Yesterday Thunder succeeded, Lightning timed out and Rain failed to reserve inventory.

God was delighted. In the old days, when a crop failed, the farmer could march straight up to the altar and curse Him by name. This year the barley was dead before the farmer found out which department to curse.

---

据说上帝最初创造的世界是个单体应用。调用一次下雨的函数，乌云、打雷、闪电、下雨全办了。后来架构师觉得耦合度太高，总不能为了把雷声调小一点，就把整个宇宙重新部署一遍吧？

现在好了，四个团队都能独立上线。

昨天下午，打雷成功，闪电超时，雨水扣库存失败。

上帝对这次改造非常满意。往年碰上大旱，农民站在田头，仰起脸来就知道该骂谁。

今年麦子都干死了，还没打听出来归哪个部门管。

## 2 · The queue / 消息队列

Too many farmers prayed at once during a drought. The engineers added a message queue. Average response time fell from three days to eight milliseconds.

The farmer was impressed. He’d barely got to “Our Father” before an angel popped up to tell him his prayer had been accepted.

The actual rain arrived two months later during his daughter’s outdoor wedding.

He clicked Cancel. The cancellation went straight into the same queue.

---

遇上大旱，几百万农民同时祷告，服务器扛不住。工程师加了个消息队列，平均响应时间从三天降到了八毫秒。

农民挺惊喜，以前磕三个头都没动静，现在脑门还没碰到地，天使就出来告诉他，您的求雨申请已受理。

两个月后，女儿办露天婚礼，雨到了。

他赶紧点取消。取消请求也排进了那个队列。

## 3 · At least once / 至少一次

Heaven will keep sending rain until it gets a receipt. The farmer asked the courier why he’d brought a second downpour when he could see perfectly well that the wedding was already under water.

“I know,” said the courier. “But your signature got wet.”

---

天庭采用至少一次投递。农民问送雨的天使，你看这酒席都漂起来了，怎么还送第二遍？

天使说，我知道你收到了。可是你刚才签收的那个单子，字让雨洇了。

## 4 · Distributed consensus / 分布式共识

Five weather stations voted on whether the drought was over. Three on the hill reported no flooding. The two by the river had stopped responding.

The majority agreed that it was safe to continue.

The engineer who designed the system was particularly pleased. Losing two whole stations hadn’t interrupted the service for a second.

---

五个气象站投票决定还要不要继续下雨。山顶三个站都说没看见积水，河边两个站已经联系不上了。

三票通过，继续下。

设计这套分布式系统的工程师特别高兴。一下子挂了两个节点，业务愣是一秒钟都没停。

## 5 · Kubernetes / 方舟上云

Noah once saved the animals with one ark. A consultant spotted a single point of failure and recommended three replicas in separate availability zones.

When the flood came all three were still Pending. None of the available nodes met the storage requirements.

Noah asked the consultant if he knew how to swim.

“Of course. Send me the address of the pool. I’ll try it in staging first.”

---

挪亚当年一艘方舟就救了那么多动物。后来顾问指出这是严重的单点故障，建议引入 Kubernetes，跨三个可用区各部署一艘。

洪水来的时候，三艘方舟全在 Pending，没有节点能满足存储要求。

挪亚问顾问，会游泳吗？

顾问说会，您把泳池地址发我，我先在测试环境游一遍。

## 6 · Big data / 大数据

People used to believe God knew everything. Then they invented big data. God now knows you bought a refrigerator yesterday and thinks you could use six more.

The farmer laughed at this and ordered a pump.

By midnight he’d bought all seven. The recommendation team won an award. The rain team supplied a testimonial.

---

以前人们相信上帝无所不知。后来有了大数据，上帝知道你昨天买了台冰箱，并认为你今天可能还需要另外六台。

农民看完这个笑话乐了，顺手下单买了台抽水机。

到半夜，推荐的另外六台他也买了。

年底推荐部门拿了个奖。上台领奖时，特意感谢了一直在给他们下雨的兄弟部门。

---

[← The Port · 上帝迁移记](port.md) · [The Municipal Works · 城建志 →](works.md)
