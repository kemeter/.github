<p align="center">
  <a href="https://kemeter.cloud">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="kemeter-white.svg">
      <img src="kemeter.svg" width="96" height="96" alt="Kemeter logo">
    </picture>
  </a>
</p>

<h2 align="center">Kemeter</h2>

<p align="center">A European sovereign PaaS: deploy your applications with a simple <code>git push</code>.</p>

[Kemeter](https://kemeter.cloud) builds and runs your applications from your Git repository: PHP,
FrankenPHP, Node.js, Bun, Python, Go, Rust, Ruby, Java, static sites or any Docker image, with
managed databases and persistent volumes alongside. Use it as a managed service, in hybrid mode,
or on-premise on your own servers: your data stays where you decide.

### Open source

The building blocks of the platform are open source, under the MIT license.

- **[Ring](https://github.com/kemeter/ring)**: a lightweight workload orchestrator with declarative
  deployments. A single binary, no control plane.
- **[Sōzune](https://github.com/kemeter/sozune)**: a reverse proxy built on Sōzu, with service
  discovery across Docker, Kubernetes, Nomad, Ring and more, automatic HTTPS and hot reload.
- **[Cheti](https://github.com/kemeter/cheti)**: an ACME DNS-01 challenge library for Rust, with
  pluggable DNS providers.
- **[http-wasm](https://github.com/kemeter/http-wasm)**: a Rust host for the http-wasm ABI, to run
  portable HTTP middleware compiled to WebAssembly.

Sōzune plugins, compiled to WebAssembly:
[CrowdSec bouncer](https://github.com/kemeter/sozune-crowdsec),
[Umami analytics](https://github.com/kemeter/sozune-umami),
[redirection.io](https://github.com/kemeter/sozune-redirectionio).

### Use Kemeter

- **[CLI](https://github.com/kemeter/cli)**: manage your applications from your terminal.
- **[Terraform and OpenTofu provider](https://github.com/kemeter/terraform-provider-kemeter)**:
  manage applications and addons as code.
- **[Documentation](https://kemeter.cloud/documentation)**: start with the quickstart.
