# The Port of the Almighty · 上帝迁移记

## 1 · Rewrite it in Rust / 万物皆可重写

On the sixth day God created man. On the seventh man invented Rust and rewrote God.

The new God was memory-safe. Unfortunately the team hadn’t got round to porting miracles, so the first time someone prayed, God panicked.

A priest filed a bug. The maintainer asked for the smallest prayer that would reproduce it.

“Help.”

---

据说上帝在第六天创造了人类。第七天，人类发明了 Rust，顺手把上帝也重写了。

重写完上帝倒是内存安全了，可惜神迹那块还没迁过来，现在一祷告就 panic。

牧师提了个 Issue。维护者嫌祷告词太长，让他提供一个能稳定复现的最小用例。

牧师回了两个字。

「救命。」

## 2 · Benchmarks / 性能对比

The README claimed a 400-fold improvement in prayer response time.

A monk pointed out that the old version of the feeding of the five thousand had actually fed five thousand people. The Rust version returned an error as soon as it counted the bread.

The authors agreed that the comparison was unfair. They reran the benchmark with nobody present.

Both versions fed everyone. Rust still won.

---

项目 README 宣称，新版上帝响应祷告的速度提升了四百倍。

有人指出，旧版处理五饼二鱼的请求，最后真的喂饱了五千人。新版数完饼就报错了，当然快。

作者承认测试不够公平，于是把现场人数改成了零，重新跑了一遍。

这次两个版本都喂饱了在场的所有人。Rust 还是快。

## 3 · Production / 生产环境

A year later the team announced that the migration was complete. Even sunrise now ran through a safe Rust interface.

The sexton asked if he could finally shut down the old server in the bell tower. The architect opened the implementation.

```rust
pub fn sunrise() {
    unsafe { legacy_god::sunrise() }
}
```

He looked out of the window. “Let’s give it till morning.”

---

一年后，团队宣布迁移全部完成，连日出都有了内存安全的 Rust 接口。

敲钟人问，那钟楼里那台跑旧版上帝的服务器能关了吧？电费交两份都交一年了。

架构师点进日出的实现。

```rust
pub fn sunrise() {
    unsafe { legacy_god::sunrise() }
}
```

他往窗外看了一眼。

「再跑一宿吧。」

---

*The opening adapts 流灵苏’s joke about rewriting God in Rust. · 开篇改编自网友「流灵苏」的 Rust 重写上帝段子。*

[← On Original Sin · 论所有权与原罪](ownership.md) · [Rain on Demand · 求雨记 →](rain.md)
