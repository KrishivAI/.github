<p align="center">
  <a href="https://krishiv.ai">
    <img src="assets/krishiv-banner.svg" alt="Krishiv" width="100%">
  </a>
</p>

<h3 align="center">An open data stack in Rust, for the people and the AI agents who work with data.</h3>

<p align="center">
  <a href="https://github.com/KrishivAI/krishiv-engine"><img src="https://img.shields.io/github/stars/KrishivAI/krishiv-engine?style=social&label=Star%20the%20engine" alt="Star krishiv-engine"></a>
  &nbsp;
  <a href="https://github.com/KrishivAI/krishiv-platform"><img src="https://img.shields.io/github/stars/KrishivAI/krishiv-platform?style=social&label=Star%20the%20platform" alt="Star krishiv-platform"></a>
  &nbsp;
  <a href="https://krishiv.ai"><img src="https://img.shields.io/badge/web-krishiv.ai-0A0B0C.svg" alt="Website: krishiv.ai"></a>
</p>

Krishiv is two open-source projects that work together: an engine that runs the PySpark and Spark SQL you already
write for Apache Spark™, without the JVM, and a self-hosted lakehouse platform built around it.

<table>
<tr>
<td width="50%" valign="top">

### [Krishiv Engine](https://github.com/KrishivAI/krishiv-engine)

**Spark in Rust, no JVM.** Run your existing PySpark and Spark SQL on a vectorized, Apache Arrow-native engine: in your
own process, or as a server that any Spark Connect client can reach. Batch today; streaming and always-fresh views are
planned.

- `pip install krishiv`, or `cargo add krishiv`
- Apache-2.0 &middot; latest release [v0.3.2](https://github.com/KrishivAI/krishiv-engine/releases/latest)
- Benchmarks, with the method, on [krishiv.ai/benchmarks](https://krishiv.ai/benchmarks)

⭐ [**Star the engine**](https://github.com/KrishivAI/krishiv-engine)

</td>
<td width="50%" valign="top">

### [Krishiv Platform](https://github.com/KrishivAI/krishiv-platform)

**The open lakehouse for humans and agents.** One copy of your data as Apache Iceberg tables, a built-in Iceberg REST
catalog, computes that start on demand and stop when idle, sign-in and access control, query history and a web
console. Self-hosted with Docker Compose.

- AGPL-3.0-only &middot; latest release [v0.1.0](https://github.com/KrishivAI/krishiv-platform/releases/latest), signed
- Planned next: teams, and an MCP server for AI agents

⭐ [**Star the platform**](https://github.com/KrishivAI/krishiv-platform)

</td>
</tr>
</table>

### More from Krishiv

| Repository | What it is |
|---|---|
| [krishiv-cli](https://github.com/KrishivAI/krishiv-cli) | One `krishiv` command for the engine and the platform |
| [learn-pyspark-30-days](https://github.com/KrishivAI/learn-pyspark-30-days) | Learn PySpark in 30 days: real PySpark, no Java, no cluster |
| [krishiv-examples](https://github.com/KrishivAI/krishiv-examples) | Small runnable examples for the engine |
| [sarathi](https://github.com/KrishivAI/sarathi) | An embeddable agent harness in Rust |

<sub>Apache Spark™, Apache Iceberg™ and Apache Arrow™ are trademarks of the Apache Software Foundation. Krishiv is not
affiliated with or endorsed by the Apache Software Foundation.</sub>
