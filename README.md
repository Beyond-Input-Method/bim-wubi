# bim-wubi

超越输入法的五笔方案仓。这里存放五笔 86、极点五笔、五笔拼音混输，以及对应的 14 键变体。方案由 Rime / BIMKit 加载，客户端方案选单直接读取各 `*.schema.yaml` 里的 `switches` 文案。

本仓是方案源。运行时还会叠加共享资源仓 [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)，包括反查用的 `pinyin_simp`、OpenCC 词表和公共 Lua。

## 启用方案

`default.custom.yaml` 里当前启用的方案如下。第一项是默认方案。

| schema_id | 名称 | 说明 |
|---|---|---|
| `wubi86` | 五笔86 | 86 版五笔，`z` 进入拼音反查 |
| `wubi86_jidian_14` | 极点五笔86 14键 | 极点码表，14 键布局 |
| `wubi86_jidian` | 极点五笔86 | 极点码表，含日期翻译和重复上屏 |
| `wubi86_jidian_pinyin` | 极品五笔拼音混输 | 五笔与拼音混输 |
| `wubi86_jidian_pinyin_14` | 极品五笔拼音混输 14键 | 混输的 14 键布局 |
| `wubi86_14` | 五笔86 14键 | 86 版五笔的 14 键布局 |
| `wubi_pinyin` | 五笔·拼音 | 五笔与拼音混输 |
| `wubi_pinyin_14` | 五笔·拼音 14键 | 混输的 14 键布局 |

目录里还保留未进入当前选单的方案，例如 `wubi_trad`、`wubi86_jidian_trad`、`wubi86_jidian_trad_pinyin`。这些文件继续使用原来的 `zh_trad` 开关，部署时不会自动出现在产品选单中。

## 方案选单

启用方案的开关顺序与拼音产品对齐，并保留五笔自己的字集开关：

| 顺序 | name | 菜单文案 |
|---|---|---|
| 1 | `ascii_mode` | 中文输入 / 英文输入 |
| 2 | `ascii_punct` | 中文标点 / 英文标点 |
| 3 | `traditionalization` | 简体 / 繁体 |
| 4 | `emoji` | 关闭表情 / 开启表情 |
| 5 | `full_shape` | 半角 / 全角 |
| 6 | `extended_charset` | 常用字集 / 扩展字集 |

简繁由 `simplifier@traditionalize` 处理，OpenCC 配置为 `s2t.json`。表情由 `simplifier@emoji` 处理，词表为 SharedSupport 中的 `opencc/emoji.json`。`default.custom.yaml` 会记住 `ascii_punct`、`traditionalization`、`emoji`、`full_shape`、`extended_charset`。

方案选单快捷键为 `F4`、`Control+0`、`Shift+Control+0`。

## 目录结构

```
bim-wubi/
├── default.custom.yaml          # 启用方案、选单记忆、按键与标点补丁
├── info.yaml                    # 产品展示名、主题映射、设备与键位标签
├── wubi86.schema.yaml           # 五笔 86
├── wubi86_14.schema.yaml
├── wubi_pinyin.schema.yaml
├── wubi_pinyin_14.schema.yaml
├── wubi86_jidian.schema.yaml    # 极点五笔
├── wubi86_jidian_14.schema.yaml
├── wubi86_jidian_pinyin.schema.yaml
├── wubi86_jidian_pinyin_14.schema.yaml
├── wubi86.dict.yaml             # 86 码表
├── wubi86_jidian.dict.yaml      # 极点码表
├── wubi86_jidian_extra.dict.yaml
├── wubi86_jidian_extra_district.dict.yaml
├── wubi86_jidian_user.dict.yaml
├── wubi86_jidian_user_hamster.dict.yaml
├── lua/                         # 极点日期翻译、单字优先等
└── themes/t14_wubi/             # 14 键五笔主题
```

`build/`、`user.yaml` 是部署产物，不要当作方案源修改。

## 输入约定

- 五笔 86 与拼音混输方案以 `z` 为拼音反查前缀，反查词典是 SharedSupport 的 `pinyin_simp`。
- 极点方案使用 `wubi86_jidian` 词典，并挂载 `lua/wubi86_jidian_date_translator.lua` 做日期时间候选。
- 14 键方案通过 `info.yaml` 映射到 `themes/t14_wubi`。
- 候选过滤包含 `tx_filter`、`stroke_filter`，需要对应的 BIMKit / librime 插件。

## 部署

方案目录作为 Rime 用户目录，SharedSupport 作为共享目录。可用仓库中的 `rime_deployer` 编译：

```bash
rime_deployer --build <bim-wubi 目录> <SharedSupport 目录> <bim-wubi 目录>
```

部署前确认 SharedSupport 已包含：

- `pinyin_simp` 反查方案与词典
- `opencc/emoji.json`、`emoji.txt`、`others.txt`
- `opencc/s2t.json`

修改 `*.schema.yaml`、`*.dict.yaml` 或 `default.custom.yaml` 后需要重新部署，客户端才会读到新的选单和候选。

## 相关仓库

- [SharedSupport](https://github.com/Beyond-Input-Method/SharedSupport)：共享方案、OpenCC、Lua
- [space](https://github.com/Beyond-Input-Method/space)：主题、默认方案入口
- [bim-pinyin](https://github.com/Beyond-Input-Method/bim-pinyin)：拼音方案，开关基准
