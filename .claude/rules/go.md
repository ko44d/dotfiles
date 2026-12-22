---
paths:
  - "**/*.go"
---

# Goのルール

リポジトリの CLAUDE.md を優先する。

- 公開識別子のドキュメントコメントは書かない。
- テストはGinkgo + Gomega + mockgenで書く。
- `DescribeTable`・`gomock.Any()`・`AnyTimes()` は使わない。
- 戻り値を `_` で捨てない。
