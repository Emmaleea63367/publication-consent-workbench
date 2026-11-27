# 联合论文的署名同意与分发边界

稿件由合作单位交付出版社，索引方另取可公开著录字段。样本以正文摘要指代定稿正文，作者字段、对外编号和接收回执独立提供。 数据只在本地演练使用。

## 运行

使用 Python 3.11 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务默认监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

## 容器运行

以下命令从当前目录构建镜像并启动资料服务。镜像固定为 Python 3.11.14，首次构建会取得公开基础镜像。端口仅映射到宿主机的回环地址，收件记录保存在命名卷。

```sh
docker build -t publication-consent-workbench . && \
  docker run --rm -p 127.0.0.1:8765:8765 -v publication-consent-workbench-data:/data publication-consent-workbench
```

服务启动后仍可从宿主机查询上述 `/health` 地址。构建镜像后可以独立运行资料和接口测试。

```sh
docker run --rm --network none publication-consent-workbench python3 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `identity` | `principal` |
| `index` | `index-status` |
| `manuscript` | `edition` |
| `publisher` | `delivery` |
| `roster` | `claim`、`withdrawal` |

登录来源交付已验证的 `issuer` 和 `subject` 对。单位的 `roster` 记录用于核对作者的具名认领，`claim` 是人员在某稿件某席位的登记编号。稿件中的 `text_digest` 指正文摘要，与作者名单版本分开。稿件 `display` 字段按收件方分别列明各作者公开字段。收件方回执中的 `request` 定位原请求，`edition` 是稿件组合版本，`publication_id` 是外部编号。`received` 是接收，`live` 是已公开，`declined` 是明确拒绝，`unknown` 是仍无最终信息。索引回执可另报 `staged`。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `publisher`。请求引用稿件号、组合版本、对外编号与发布或更正动作。
- `index`。暂存、发布和更正提交引用相同的组合版本及对外编号，表示请求的动作。
