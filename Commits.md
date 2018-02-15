Similar to how events build history in time, commits builds our software in time. As historians tries to understand specifics of a single event with great effort, we have all the opportunity to escape those efforts and help ourselves read our history a lot easier.

### Commit Style

#### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

#### Example

```
fix(middleware): ensure Range headers adhere more closely to RFC 2616

Add one new dependency, use `range-parser` (Express dependency) to compute
range. It is more well-tested in the wild.

Fixes #2310
```