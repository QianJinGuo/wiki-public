---

title: "Why Drizzle ORM couldn't publish new releases on NPM for a month | vlt /vōlt/"
created: 2026-06-26
updated: 2026-12-12
type: entity
tags: [article]
source: "[[raw/articles/blog-packument-size-limits]]"
sources:
  - raw/articles/blog-packument-size-limits
review_value: 8
review_confidence: 9
review_stars: 4
review_recommendation: strong
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Why Drizzle ORM couldn't publish new releases on NPM for a month | vlt /vōlt/

> **来源**: [Why Drizzle ORM couldn't publish new releases on NPM for a month | vlt /vōlt/](https://vlt.io/blog/packument-size-limits)



On June 4th the [Drizzle ORM](https://orm.drizzle.team/) team [published on Twitter](https://x.com/DrizzleORM/status/2062629339556921581) that they were no longer able to publish new releases to NPM due to running into a 100 MB limit for 'packuments'. ^[raw/articles/blog-packument-size-limits.md]

This eventually [got resolved with the help of NPM support](https://x.com/andrii_sherman/status/2067495638489592156) by deleting a number of unused older versions. ^[raw/articles/blog-packument-size-limits.md]

There was some confusion in the replies to the tweets, and since it's not the first time we've seen this issue crop up, we thought it might be interesting to explain what this limit is, how we got here and some steps you can take to avoid running into this. ^[raw/articles/blog-packument-size-limits.md]

## Manifests

When you run npm publish in your project and you've successfully authenticated, the client submits the package and its metadata to the registry. ^[raw/articles/blog-packument-size-limits.md]

This is a big JSON object that contains:

*   A copy of your package.json.
*   A base64 encoded tarball.
*   A bunch of metadata

The registry annotates that package.json with some extra meta-data for security and other reasons, and now calls it a 'manifest'. This manifest is available on the registry after publishing. For example, here's a link to a manifest of a recent Drizzle release: ^[raw/articles/blog-packument-size-limits.md]

[https://registry.npmjs.org/drizzle-orm/0.45.2](https://registry.npmjs.org/drizzle-orm/0.45.2) ^[raw/articles/blog-packument-size-limits.md]

It mostly looks like a package.json file. Notably this is a pretty large example due to drizzle having a lot of individual ESM exports. It clocks in at **131 KB**, which is one of the bigger ones I've seen. ^[raw/articles/blog-packument-size-limits.md]

## Packuments

NPM was originally built on CouchDB, which is a document store (a kind of database that's more like a big key value store than a table with rows, columns and queries). ^[raw/articles/blog-packument-size-limits.md]

For the NPM CLI to be able to find out about all versions of a package the decision was made to create a new kind of document that has metadata about the entire package and all its versions. This is called a 'packument'. ^[raw/articles/blog-packument-size-limits.md]

The packument is automatically updated by the registry, and actually contains all the manifests of every version ever released. For example, you can take a look at this packument of React here: ^[raw/articles/blog-packument-size-limits.md]

[https://registry.npmjs.org/react](https://registry.npmjs.org/react) ^[raw/articles/blog-packument-size-limits.md]

This is 6MB, which is not bad for its 2,841 published versions. The registry makes an effort to strip out some unneeded elements from the manifest/package.json before adding it to the packument, but it keeps all the exports. ^[raw/articles/blog-packument-size-limits.md]

## The 100 MB limit.

These packuments are always downloaded in full whenever you install a new package (e.g.: not from a lockfile). So it made sense to set a sensible upper limit for how large they can be, and _100 MB_ was chosen (before compression). This limit in itself feels reasonable given how often it gets downloaded, to prevent abuse and given that it might be passed to JSON.parse() by all kinds of tools. ^[raw/articles/blog-packument-size-limits.md]

But you can easily see then that at Drizzle's _131 KB_ per release, it only takes about 763 releases to max out. It also seems that Drizzle recently started automatically publishing snapshot releases straight from git commits, which made them run into this limit even quicker. ^[raw/articles/blog-packument-size-limits.md]

Once that limit is reached, the NPM registry will simply refuse any new versions from being published. ^[raw/articles/blog-packument-size-limits.md]

A long time ago it would have been possible for them to simply delete old or uninteresting versions, but NPM now [prevents versions from being deleted after 72 hours of when it was published](https://docs.npmjs.com/policies/unpublish) to help with security and maintaining stability in the ecosystem. ^[raw/articles/blog-packument-size-limits.md]

The only option Drizzle had was to try to get in touch with the (small and understaffed) NPM team at Github so they could delete packages on their behalf, which took a while. ^[raw/articles/blog-packument-size-limits.md]

## Is my project at risk of hitting this limit?

Run the following command (replacing the package name) to see the size of your packument currently: ^[raw/articles/blog-packument-size-limits.md]

`curl -s https://registry.npmjs.org/react | wc -c | awk '{printf "%.2f MiB\n", $1/1024/1024}'` ^[raw/articles/blog-packument-size-limits.md]

## How can I avoid large manifests?

Probably the top suggestion we'd make is don't publish all your dev builds. ^[raw/articles/blog-packument-size-limits.md]

Most of your users will never care about these and they will perpetually contribute to the total download size of every future fresh install ever, which not only slows it down, it's also wasteful. ^[raw/articles/blog-packument-size-limits.md]

There are alternative registries available, which might be a better place for dev builds. (if your open source project needs this, we give out free accounts to our private registry product. us to get access). ^[raw/articles/blog-packument-size-limits.md]

If your package.json is large, it might also be wise to just keep an eye on your total packument size so you can take proactive steps before you max out. ^[raw/articles/blog-packument-size-limits.md]

## Fixing registry inefficiencies

In an ideal world clients could just tell the registry that they are only interested in stable packages, or which version ranges they are looking for. ^[raw/articles/blog-packument-size-limits.md]

This would allow the server to only return eligible versions, dramatically reducing the total bandwidth required for fresh installs. ^[raw/articles/blog-packument-size-limits.md]

This could be implemented as a query parameter in a backwards-compatible way. If other registries or clients are interested in putting something together, we'd love to chat! ^[raw/articles/blog-packument-size-limits.md]

## What our registry does

While Drizzle's packument is now back to 61 MiB, our NPM mirror is taking a slightly different approach. We work of an allow-list to only add things to the packument that we know is needed for installs. ^[raw/articles/blog-packument-size-limits.md]

So, running that same curl command on our mirror only has Drizzle at **1.7 MiB** so far. Lots of room to grow! ^[raw/articles/blog-packument-size-limits.md]


## 深度分析

### An append-only aggregate inherited from CouchDB

npm was originally built on CouchDB, a document store without the query machinery of a relational database, so the CLI needed a single document holding metadata for every published version of a package — the packument^[raw/articles/blog-packument-size-limits.md:40-42]. The registry keeps one such aggregate JSON document per package and appends each new version's manifest to it, permanently^[raw/articles/blog-packument-size-limits.md:44]. The design buys client simplicity (one GET resolves the full version list, dist-tags and deprecation state) at the cost of a document that grows monotonically with the package's history, and the cost is not paid by the publisher who created it: every fresh install — anything not served from a lockfile — downloads the entire packument, forever, for every consumer^[raw/articles/blog-packument-size-limits.md:52]. React, with 2,841 versions, sits at a tolerable 6 MB only because the registry strips some fields before aggregation while keeping every exports entry^[raw/articles/blog-packument-size-limits.md:48]. Drizzle sits at the other extreme: a 131 KB per-release manifest, among the largest the author had seen, because of its unusually fine-grained ESM exports^[raw/articles/blog-packument-size-limits.md:36]. Packument growth is therefore multiplicative in two independent levers — per-version manifest size and per-history version count — and Drizzle pushed both at once.

### The arithmetic of a slow-burn outage

The 100 MB cap (measured pre-compression) converts directly into a hard release budget: at 131 KB per release, roughly 763 versions exhaust the account^[raw/articles/blog-packument-size-limits.md:54]. What made Drizzle burn through it quickly was not one bad decision but a rate change: it had started publishing snapshot releases straight from git commits, so version issuance decoupled from human release judgment and ran at CI speed^[raw/articles/blog-packument-size-limits.md:54]. Failures of this class are easy to miss because the signal arrives late and far from the cause: the refusal surfaces at `npm publish`, months after the decisions that set the burn rate (export granularity, snapshot policy), and reads as a registry outage rather than a self-inflicted budget overrun. The article's own numbers make the budget legible in advance — packument size is a one-line `curl | wc -c` away^[raw/articles/blog-packument-size-limits.md:64-66] — so the real failure mode was not ignorance of the limit but the absence of any monitoring or budgeting for it.

### Irreversibility by policy, remediation by favor

The historical escape hatch was deletion: prune old or uninteresting versions and keep publishing. npm's unpublish policy now forbids deleting versions more than 72 hours after publication, a rule adopted for security and ecosystem stability^[raw/articles/blog-packument-size-limits.md:58]. Combined with the append-only packument, this turns a package into a strictly append-only structure: authors can add versions but can never subtract, so packument size is not merely monotonically increasing but unmanageable — no self-service path to shrink it exists. The only remaining lever was asking the npm team at GitHub — described in the article as small and understaffed — to delete versions on Drizzle's behalf, and that human-in-the-loop remediation took a while^[raw/articles/blog-packument-size-limits.md:60]; the publish freeze announced on June 4th ended only when npm support purged the unused older versions^[raw/articles/blog-packument-size-limits.md:18], roughly a month later by the article's own framing. The structural lesson: the unpublish policy, justified at the ecosystem level, silently centralized remediation into a single bottleneck team, so recovery latency scaled with npm's support capacity rather than with the affected project's urgency.

### The limit is legitimate; the protocol is the defect

Nothing in the article argues against the cap itself: packuments get passed to JSON.parse by all kinds of tooling, are downloaded constantly, and a ceiling is a reasonable abuse guard^[raw/articles/blog-packument-size-limits.md:52]. The defect sits one level up, in the protocol: the registry API offers no way for a client to say which versions it actually needs, so the server must ship the entire history to satisfy even a single-pin install. The proposed fix is a backwards-compatible query parameter letting clients declare stable-only or a version range, so the server returns only eligible versions and fresh-install bandwidth collapses accordingly^[raw/articles/blog-packument-size-limits.md:80-82]. vlt's own mirror quantifies how much fat a smarter server can cut: by allow-listing only fields known to be needed for installs, Drizzle's packument drops from 61 MiB on npmjs to 1.7 MiB^[raw/articles/blog-packument-size-limits.md:88-90] — a ~97% reduction suggesting most of the aggregate is dead weight from the install path's point of view.

### Automation multiplies; budgets must be explicit

The generalizable failure: once publishing becomes a default CI action rather than a deliberate release decision, the accumulation rate escapes human intuition while the resource it consumes — registry storage that every future install must re-download — remains finite and fixed. This is the [[concepts/harness-engineering-framework|Harness Engineering]] position that automated pipelines must budget systemic resource ceilings, not only execution time, and it sits in the same family as the [[entities/npm-supply-chain-compromise-postmortem|npm supply chain compromise postmortem]]: both are failures of npm's centralized registry infrastructure that propagate ecosystem-wide, differing only in class — capacity here, security there. The preventive posture follows from the arithmetic: keep dev and snapshot builds out of the main registry, since they tax every future fresh install permanently^[raw/articles/blog-packument-size-limits.md:70-72] and belong on alternative registries instead^[raw/articles/blog-packument-size-limits.md:74]; watch total packument size proactively so intervention happens before maxing out^[raw/articles/blog-packument-size-limits.md:76]; and treat headroom (100 MB minus current size, divided by per-release cost) as an explicit budget whose burn rate is alertable in the release pipeline, exactly like CI minutes or disk quota.


## 实践启示
1. 不要把 dev/snapshot build 发布到主 registry——它们永久计入每次全新安装的下载量^[raw/articles/blog-packument-size-limits.md:70-72]。
2. 用 `curl -s https://registry.npmjs.org/<pkg> | wc -c` 定期检查 packument 大小，建立触顶预警^[raw/articles/blog-packument-size-limits.md:62-66]。
3. 收敛 package.json 体积与 ESM exports 粒度——单版本 manifest 越大，可发布版本数上限越低^[raw/articles/blog-packument-size-limits.md:32-36]。
4. 优先选用 allow-list 型镜像注册表：61 MiB 压到 1.7 MiB 说明裁剪空间巨大^[raw/articles/blog-packument-size-limits.md:88-90]。
5. 自动发布流水线必须评估版本累积速率，把 registry 配额当作与 CI 时长同类的资源预算^[raw/articles/blog-packument-size-limits.md:52-54]。
6. 注册表协议设计优先向后兼容的按需查询参数，从源头消除 packument 膨胀^[raw/articles/blog-packument-size-limits.md:80-84]。

→ [[raw/articles/blog-packument-size-limits|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

