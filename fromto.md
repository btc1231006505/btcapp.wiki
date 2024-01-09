

FromTo  MetaProtocol  协议介绍


Author: btc1231006505@163.com

Link: https://github.com/btc1231006505/btcapp/wiki/fromto

# fromto 和 brc20 相同和区别

原则上，尽量接近 brc20 操作.

相同处在于 ，地址在 utxo 部分，
 mint/transfer 在 witness；

不同处在于，fromto 是 account 模式，mint 很接近，transfer 无需两步走，直接操作 更简单.

几种玩法改进，具体如下.

# fromto 4币 背景 ft/naka/moto/fomo

# 1  ft
地位类似 ordi，
含义可以是 fromto,
也可以是 fungible token
 
整体 21m，每次 mint 发 1000 个，
 一共 21k， 类似 ordi.


# 2 naka /3 moto
 总量都是 2099999997690000，
 目的就是 科普和游戏，希望
 更多人 知道，21m BTC 是 近似值，
 准确数目是上面数字，而且 BTC
 100 年周期太长，改成 1 年/10 年，
 大家更有 切身感受.

 两个原理类似，也是 聪 的总量，
 每次 mint 按照 BTC 减半规律 先大后小.

 naka  
  第一个 2100 区块/14 天左右，
  得到一半，平均分给所有 mint 地址.
 下个 2100 区块，得到 1/4，
 以此类推，大概 一年多 mint 结束

 moto 类似，就是 改 21000 区块 减半，
 大概 10 年结束
 

# 4 fomo
 引入 fomo3d 机制，除了 btc 发币
 深入人心，fomo3d 也有比较大影响力，
 可以实验最大可能 mint 次数.

 sats 是 21m，
 项目计划 1.23g/50=24.6m 总量，
 每次 mint  打 50 个 币.

 如果 2100 区块/14 天左右
 减半周期没有人打，就游戏结束，
 最好一个 mint 的 last.winner 获得 1050000=50*21k 个，余下
 发给地址 Genesis 地址.

激励不能太小，也不好太大，
太大可能影响正常挖矿，
千分之一，可能比较合适.

(为什么采用 1231006505 数字，，BTC Genesis UTC 时间是 这个数字，cpp 代码也 有这个数字，它是 BTC 的时间开始的地方，至于 50 个/mint，也是 采用 最早 50btc/block，每个数字尽量采用
BTC 内部常用参数. )

# 部署小改进

一次 deploy 铭文，
可以多个 tick,
安全性也没区别，
可以简化步骤.


# mint 


操作： 发送 json，就可以mint
类似 brc20 mint，就是 amt 要注意一下. 


(比如 okx 钱包， 选择 brc20 的
右边 text 选项，然后填入 json 文本.
可以参考：
https://docs.qq.com/doc/DVURJZWdSTWdYZW9L okx 钱包截图，
)

如果希望挖 naka：
{"p":"fromto-algo",
"op":"mint",
"tick":"naka",
"amt":"max" 
}

如果希望挖 moto：
{"p":"fromto-algo",
"op":"mint",
"tick":"moto",
"amt":"max" 
}

如果希望挖 fomo：
{"p":"fromto-algo",
"op":"mint",
"tick":"fomo",
"amt":"50" 
}

如果希望挖 ft：

{"p":"fromto-algo",
"op":"mint",
"tick":"ft",
"amt":"1000" 
}


参考文献：

https://en.bitcoin.it/wiki/Controlled_supply （33cycles 6930k blocks）

cycle units
1 1050000000000000
2 525000000000000
3 262500000000000
4 131250000000000
...
31 840000
32 420000
33 210000


2024-0109


