<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png">
    <img alt="Hello World — Resonate example" src="./assets/banner-dark.png">
  </picture>
</p>

<p align="center">
  <a href="https://resonatehq.github.io/examples-ci/">
    <img src="https://img.shields.io/endpoint?url=https://resonatehq.github.io/examples-ci/status/example-hello-world-ts.json" alt="examples-ci status">
  </a>
</p>

# Classic 'Hello World!'

**Resonate TypeScript SDK**

Get started with a classic "Hello World!" example.

This example executes `foo()` as a workflow where, `bar()`, and `baz()` are blocking steps.
The workflow produces a greeting contributed to by each of the functions.

## How to run this example

This example does NOT require the use of a Resonate Server.

Install dependencies:

```shell
bun install
```

Run script:

```shell
bun run index.ts
```
