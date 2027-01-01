# 2027-01 Monthly Index

- (2027-01-01) [String operations are evil](2027-01-01-string-operations-are-evil.md)
  - 文章指出，把字符串当系统通用接口、靠拆分拼接匹配操作，会让数据被误解释为指令，引发注入和路径等漏洞。作者主张边界处编解码，内部用结构化类型，字符串仅用于人读和渲染。
  - Tags: #read
