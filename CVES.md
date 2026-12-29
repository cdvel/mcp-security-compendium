# MCP CVE tracker

362 advisories and 222 malicious packages that touch MCP, newest first, stored as [OSV](https://ossf.github.io/osv-schema/) records in `data/cves/`. Which advisories are in scope is in [CONTRIBUTING.md](CONTRIBUTING.md#cve-tracker); excluded ones are in `data/cve-exclusions.json`. Back to the [compendium](README.md).

## Advisories

| ID | Aliases | Package | Component | Severity | Published | Summary |
|---|---|---|---|---|---|---|
| [GHSA-56qh-7rgp-wfgr](https://osv.dev/vulnerability/GHSA-56qh-7rgp-wfgr) | CVE-2026-85735 | mcp-shell-server | Servers | high | 2026-12-22 | Incomplete git config denylist let allowlisted git run arbitrary commands through unfiltered -c keys. |
| [GO-2026-7119](https://osv.dev/vulnerability/GO-2026-7119) |  | github.com/envoyproxy/ai-gateway | Gateways and proxies |  | 2026-12-16 | CEL evaluation errors were skipped instead of denying, letting crafted requests bypass deny rules and call restricted tools. |
| [GO-2026-7120](https://osv.dev/vulnerability/GO-2026-7120) |  | github.com/envoyproxy/ai-gateway | Gateways and proxies |  | 2026-12-16 | Unverified JWT claims were trusted for authorization when OAuth was not configured, allowing forged tokens to bypass rules. |
| [GO-2026-7143](https://osv.dev/vulnerability/GO-2026-7143) |  | github.com/jmrplens/gitlab-mcp-server, github.com/jmrplens/gitlab-mcp-server/v2 | Servers |  | 2026-12-16 | HTTP mode accepted a per-request GitLab URL without blocking internal hosts, allowing server-side request forgery. |
| [GO-2026-7144](https://osv.dev/vulnerability/GO-2026-7144) |  | github.com/jmrplens/gitlab-mcp-server, github.com/jmrplens/gitlab-mcp-server/v2, github.com/jmrplens/gitlab-mcp-server/v3 | Servers |  | 2026-12-16 | Tool arguments with dot segments in API request paths redirected requests to unintended GitLab endpoints. |
| [GO-2026-7145](https://osv.dev/vulnerability/GO-2026-7145) |  | github.com/jmrplens/gitlab-mcp-server, github.com/jmrplens/gitlab-mcp-server/v2, github.com/jmrplens/gitlab-mcp-server/v3 | Servers |  | 2026-12-16 | Destructive actions such as token rotation and group transfer ran without requiring user confirmation. |
| [GHSA-xv5j-cwgj-22r4](https://osv.dev/vulnerability/GHSA-xv5j-cwgj-22r4) | CVE-2026-95858 | @circleci/mcp-server-circleci | Servers | critical | 2026-12-11 | The Host and Origin check was bypassable by non-browser clients, exposing the unauthenticated remote transport and its tools. |
| [GHSA-4pxc-9x5p-39fc](https://osv.dev/vulnerability/GHSA-4pxc-9x5p-39fc) | CVE-2026-95857 | @circleci/mcp-server-circleci | Servers | high | 2026-12-11 | Tool output and file path parameters were unvalidated, allowing arbitrary file writes and reads outside the intended directory. |
| [GHSA-6vhf-4wcm-2r83](https://osv.dev/vulnerability/GHSA-6vhf-4wcm-2r83) | CVE-2026-87003 | github.com/zzet/gortex | Servers | moderate | 2026-12-11 | Symlinked files outside the repository were indexed and returned verbatim by the search_text tool, disclosing arbitrary local files. |
| [GHSA-hvvp-67p3-j379](https://osv.dev/vulnerability/GHSA-hvvp-67p3-j379) | CVE-2026-67532 | @frontmcp/auth, @frontmcp/sdk | Servers | high | 2026-12-11 | Transparent-mode JWT verification trusted the token's own issuer and skipped audience checks, bypassing authentication. |
| [GHSA-m9x7-h9px-p447](https://osv.dev/vulnerability/GHSA-m9x7-h9px-p447) | CVE-2026-95856 | @circleci/mcp-server-circleci | Servers | critical | 2026-12-09 | An unconstrained file name was interpolated into shell commands, allowing remote command execution in the CI runner. |
| [GHSA-jwj7-74jh-p5c4](https://osv.dev/vulnerability/GHSA-jwj7-74jh-p5c4) | CVE-2026-95855 | @circleci/mcp-server-circleci | Servers | critical | 2026-12-09 | Missing Host and Origin validation allowed DNS rebinding to invoke tools with the server-held access token. |
| [GHSA-8xjg-jpfh-5257](https://osv.dev/vulnerability/GHSA-8xjg-jpfh-5257) | CVE-2026-95854 | @circleci/mcp-server-circleci | Servers | moderate | 2026-12-09 | Destructive pipeline tools lacked destructiveHint annotations, so clients could run them without confirmation. |
| [GHSA-7fcv-4hr6-54fw](https://osv.dev/vulnerability/GHSA-7fcv-4hr6-54fw) | CVE-2026-108391 | @mobilenext/mobile-mcp | Servers | high | 2026-12-08 | SSE mode bound to all network interfaces without authentication, letting anyone on the network call every tool. |
| [GHSA-x88r-fhx7-52h6](https://osv.dev/vulnerability/GHSA-x88r-fhx7-52h6) | CVE-2026-62970 | nextcloud-mcp-server | Servers | high | 2026-12-07 | User-management API checked only the Basic-auth username, letting anyone read or rewrite another user's scopes. |
| [GHSA-wfmg-598x-58c5](https://osv.dev/vulnerability/GHSA-wfmg-598x-58c5) | CVE-2026-141546 | kicad-mcp-pro | Servers | moderate | 2026-12-03 | Export tools joined unvalidated arguments into output paths, allowing writes outside the workspace root. |
| [GHSA-r32g-3hfv-h4jj](https://osv.dev/vulnerability/GHSA-r32g-3hfv-h4jj) | CVE-2026-137188 | @pinepaper.studio/mcp-server | Servers | moderate | 2026-12-01 | URL-fetching tools did not check destinations or redirects, allowing server-side request forgery. |
| [GHSA-5xhm-p3jx-2fmc](https://osv.dev/vulnerability/GHSA-5xhm-p3jx-2fmc) | CVE-2026-137187 | @zereight/mcp-gitlab | Servers | moderate | 2026-12-01 | The project allowlist was skipped for API paths without a recognised project ID, exposing other GitLab endpoints. |
| [GHSA-cjhf-76h2-4hwg](https://osv.dev/vulnerability/GHSA-cjhf-76h2-4hwg) | CVE-2026-114499 | codebase-memory-mcp | Servers | moderate | 2026-12-01 | Unbounded backtracking in ignore-pattern matching let a malicious repository stall indexing. |
| [GHSA-r2qv-x3rg-p49m](https://osv.dev/vulnerability/GHSA-r2qv-x3rg-p49m) | CVE-2026-114497 | codebase-memory-mcp | Servers | moderate | 2026-12-01 | A UI route skipped the process ownership check on Windows, allowing termination of other processes. |
| [GHSA-2vj2-hwgx-6f23](https://osv.dev/vulnerability/GHSA-2vj2-hwgx-6f23) | CVE-2026-114496 | codebase-memory-mcp | Servers | moderate | 2026-12-01 | A leading dash in a branch argument was passed to git as an option, allowing arbitrary file writes. |
| [GHSA-8xwq-xv2x-853r](https://osv.dev/vulnerability/GHSA-8xwq-xv2x-853r) | CVE-2026-114495 | codebase-memory-mcp | Servers | high | 2026-12-01 | A truncated size during artifact import caused a heap overflow when indexing a malicious repository. |
| [GHSA-vpgh-g3jg-ggx9](https://osv.dev/vulnerability/GHSA-vpgh-g3jg-ggx9) | CVE-2026-114494 | codebase-memory-mcp | Servers | high | 2026-12-01 | Unbounded query projections overflowed stack arrays, allowing a crash or memory corruption. |
| [GHSA-mf4q-589h-8gwx](https://osv.dev/vulnerability/GHSA-mf4q-589h-8gwx) | CVE-2026-137184 | @imrrd/powershell-mcp, powershell-mcp | Servers | high | 2026-11-30 | Remote management credentials were passed on the PowerShell command line, exposing them to local process monitoring. |
| [GHSA-f8rf-rcrx-h6r9](https://osv.dev/vulnerability/GHSA-f8rf-rcrx-h6r9) | CVE-2026-137189 | jupyter-mcp-server | Servers | critical | 2026-11-30 | Management routes trusted the Host header, so a forged localhost value bypassed the network restriction. |
| [GHSA-qwwm-vrm9-4mw8](https://osv.dev/vulnerability/GHSA-qwwm-vrm9-4mw8) | CVE-2026-129995 | mcp-ssh-manager | Servers | high | 2026-11-30 | Backup tool arguments were concatenated into shell commands without escaping, allowing remote code execution on SSH targets. |
| [GHSA-4jx9-2fwj-pg4j](https://osv.dev/vulnerability/GHSA-4jx9-2fwj-pg4j) | CVE-2026-77383 | mcp-ssh-manager | Servers | high | 2026-11-30 | Database tool arguments were interpolated into shell commands, allowing command execution on SSH targets, even in read-only mode. |
| [GHSA-c4hm-4h84-2cf3](https://osv.dev/vulnerability/GHSA-c4hm-4h84-2cf3) | CVE-2026-59726 | ruflo | Servers | critical | 2026-11-24 | The bridge's unauthenticated MCP endpoint, exposed by default Docker Compose settings, allowed remote command execution. |
| [GHSA-9x8x-crjq-g64h](https://osv.dev/vulnerability/GHSA-9x8x-crjq-g64h) | CVE-2026-77359 | jupyter-mcp-server | Servers | critical | 2026-11-20 | Management routes lacked Host and Origin validation, so DNS rebinding let websites hijack the Jupyter backend. |
| [GHSA-24pw-rf5p-mgp7](https://osv.dev/vulnerability/GHSA-24pw-rf5p-mgp7) | CVE-2026-77318 | jupyter-mcp-server | Servers | high | 2026-11-20 | Management routes on the HTTP transport skipped token authentication, letting unauthenticated callers redirect the Jupyter backend. |
| [GHSA-m932-63jc-4jqq](https://osv.dev/vulnerability/GHSA-m932-63jc-4jqq) | CVE-2026-130007 | github.com/reza-gholizade/k8s-mcp-server | Servers | high | 2026-11-19 | The default SSE transport had no authentication, letting any client invoke Kubernetes tools. |
| [GHSA-qx49-fqc8-xw99](https://osv.dev/vulnerability/GHSA-qx49-fqc8-xw99) | CVE-2026-115563 | mcp | Clients and hosts | high | 2026-11-19 | The OAuth client let the MCP server choose where credentials were sent, leaking client secrets and authorization codes. |
| [GHSA-q433-mp6c-8v4f](https://osv.dev/vulnerability/GHSA-q433-mp6c-8v4f) | CVE-2026-130008 | github.com/StacklokLabs/sqlite-mcp | Servers | high | 2026-11-19 | Read-only mode checked only for a leading SELECT, so statement chaining and ATTACH allowed database writes. |
| [GHSA-4rj4-rcrq-gr92](https://osv.dev/vulnerability/GHSA-4rj4-rcrq-gr92) |  | safari-mcp | Servers | moderate | 2026-11-19 | Unescaped backslashes in tool arguments let attackers break out of JavaScript string literals and run code in the page. |
| [GHSA-mx6p-3fg7-v6pj](https://osv.dev/vulnerability/GHSA-mx6p-3fg7-v6pj) | CVE-2026-77283 | obsidian-sync-mcp | Servers | high | 2026-11-19 | Missing Host and Origin validation let a public website drive the user's vault through DNS rebinding. |
| [GHSA-833v-v58w-294h](https://osv.dev/vulnerability/GHSA-833v-v58w-294h) | CVE-2026-76807 | @doist/todoist-mcp | Servers | critical | 2026-11-19 | HTTP server accepted attacker-controlled Host and Origin headers, so DNS rebinding let websites invoke tools. |
| [GHSA-w42c-h7hr-f67p](https://osv.dev/vulnerability/GHSA-w42c-h7hr-f67p) | CVE-2026-62964 | github.com/zzet/gortex | Servers | high | 2026-11-19 | Write tools exempted absolute paths from repository confinement, allowing arbitrary file writes and code execution. |
| [GHSA-vg83-hcp4-5qcc](https://osv.dev/vulnerability/GHSA-vg83-hcp4-5qcc) | CVE-2026-75518 | @apireno/domshell | Servers | moderate | 2026-11-19 | A tool that evaluates JavaScript was classed read-only, so it ran without write permission and misled approval prompts. |
| [GHSA-2m9m-6cr5-9x25](https://osv.dev/vulnerability/GHSA-2m9m-6cr5-9x25) | CVE-2026-63129 | @connorbritain/mssql-mcp-core, @connorbritain/mssql-mcp-reader, @connorbritain/mssql-mcp-server, @connorbritain/mssql-mcp-writer | Servers | high | 2026-11-19 | Write tools interpolated table names and WHERE clauses into T-SQL, allowing SQL injection. |
| [GHSA-gj7r-p794-hhq5](https://osv.dev/vulnerability/GHSA-gj7r-p794-hhq5) | CVE-2026-129235 | github.com/kubeshark/kubeshark | Servers | moderate | 2026-11-16 | The download tool wrote fetched bytes to an unvalidated destination path, allowing arbitrary file writes. |
| [GHSA-8vf2-hxg5-crqh](https://osv.dev/vulnerability/GHSA-8vf2-hxg5-crqh) | CVE-2026-129236 | github.com/kubeshark/kubeshark | Servers | high | 2026-11-16 | The start tool passed an unvalidated pod_regex into a command line, allowing argument injection and cluster takeover. |
| [GHSA-jq3q-62jc-fqq9](https://osv.dev/vulnerability/GHSA-jq3q-62jc-fqq9) | CVE-2026-68934 | code-review-mcp-server | Servers | high | 2026-11-16 | Tool parameters were interpolated into shell commands, allowing arbitrary command execution on the host. |
| [GHSA-q6jf-24jf-m3cg](https://osv.dev/vulnerability/GHSA-q6jf-24jf-m3cg) | CVE-2026-120792 | @microsoft/aspire-cli, @microsoft/aspire-cli-linux-arm64, @microsoft/aspire-cli-linux-musl-x64, @microsoft/aspire-cli-linux-x64, @microsoft/aspire-cli-osx-arm64, @microsoft/aspire-cli-osx-x64, Aspire.Cli, Aspire.Cli.linux-arm64, Aspire.Cli.linux-musl-x64, Aspire.Cli.linux-x64, Aspire.Cli.osx-arm64, Aspire.Cli.osx-x64 | Clients and hosts | high | 2026-11-11 | Deprecated MCP configuration scanner wrote configuration content to insecure temporary files. |
| [GHSA-5m6c-38r8-5w76](https://osv.dev/vulnerability/GHSA-5m6c-38r8-5w76) | CVE-2026-102943 | github.com/dagu-org/dagu/v2 | Servers | moderate | 2026-11-10 | MCP tools bypassed the path containment fix, allowing YAML file reads outside the workspace. |
| [GHSA-85gg-2gfq-q95m](https://osv.dev/vulnerability/GHSA-85gg-2gfq-q95m) | CVE-2026-87008 | code-graph-rag | Servers | high | 2026-11-09 | Structural search and replace tools followed symlinks out of the project, allowing file reads and overwrites. |
| [GHSA-9vhv-g5hf-m7m7](https://osv.dev/vulnerability/GHSA-9vhv-g5hf-m7m7) | CVE-2026-102610 | fast-agent-mcp | Servers | moderate | 2026-11-09 | The serve command bound to all interfaces without authentication; with shell access enabled, that allowed remote command execution. |
| [GHSA-wchh-mrv2-5h4q](https://osv.dev/vulnerability/GHSA-wchh-mrv2-5h4q) | CVE-2026-86041 | github.com/mayswind/ezbookkeeping | Servers | moderate | 2026-11-09 | Spoofed X-Forwarded-For headers bypassed the MCP and API token IP allowlist. |
| [GHSA-vvr2-h2jp-838m](https://osv.dev/vulnerability/GHSA-vvr2-h2jp-838m) | CVE-2026-77604 | code-graph-rag | Servers | high | 2026-11-09 | Paginated read_file MCP tool allowed path traversal and arbitrary file reads. |
| [GHSA-h7c4-q426-7jh9](https://osv.dev/vulnerability/GHSA-h7c4-q426-7jh9) | CVE-2026-76893 | @tsparticles/mcp-server | Servers | moderate | 2026-11-09 | One anonymous client could take the shared HTTP session and lock out all other clients. |
| [GHSA-4p8p-pjpq-2w7h](https://osv.dev/vulnerability/GHSA-4p8p-pjpq-2w7h) | CVE-2026-76892 | @tsparticles/mcp-server | Servers | high | 2026-11-09 | One malformed JSON request crashed the HTTP server process. |
| [GHSA-447x-qqwf-m7xq](https://osv.dev/vulnerability/GHSA-447x-qqwf-m7xq) | CVE-2026-63655 | @tsparticles/mcp-server | Servers | high | 2026-11-09 | HTTP mode buffered request bodies without a size limit, allowing remote denial of service. |
| [GO-2026-6911](https://osv.dev/vulnerability/GO-2026-6911) |  | github.com/mark3labs/mcp-go | Clients and hosts |  | 2026-11-05 | Client followed untrusted redirects and under-checked SSE endpoints, risking leaks of tokens, headers and payloads. |
| [RUSTSEC-2026-0462](https://osv.dev/vulnerability/RUSTSEC-2026-0462) |  | rmcp | Clients and hosts |  | 2026-11-05 | Streamable HTTP clients buffered response bodies without limit. |
| [GHSA-q344-5v34-gm84](https://osv.dev/vulnerability/GHSA-q344-5v34-gm84) | CVE-2026-62264 | @sylphx/pdf-reader-mcp | Servers | high | 2026-10-29 | HTTP transport ignored the configured API key and accepted unauthenticated requests. |
| [GHSA-4mfg-r38w-w8fg](https://osv.dev/vulnerability/GHSA-4mfg-r38w-w8fg) |  | mcp-sanitizer | Servers | high | 2026-10-28 | URL sanitizer let localhost and IPv6 loopback addresses through, enabling SSRF from MCP tools. |
| [GHSA-7w82-6f9j-v9jp](https://osv.dev/vulnerability/GHSA-7w82-6f9j-v9jp) |  | mcp-sanitizer | Servers | high | 2026-10-28 | File path sanitizer allowed any path under user home directories. |
| [GHSA-w4fh-qvv9-3v23](https://osv.dev/vulnerability/GHSA-w4fh-qvv9-3v23) | CVE-2026-116684 | mcp | Servers | moderate | 2026-10-27 | Server bearer authentication could not check token audience, so it accepted tokens issued for other resource servers. |
| [GHSA-5h93-6whr-6q8j](https://osv.dev/vulnerability/GHSA-5h93-6whr-6q8j) | CVE-2026-116685 | mcp | Clients and hosts | moderate | 2026-10-27 | Streamable HTTP and SSE client transports followed cross-origin redirects, sending custom headers and bodies to other hosts. |
| [GHSA-rwrf-2pqf-9j8j](https://osv.dev/vulnerability/GHSA-rwrf-2pqf-9j8j) | CVE-2026-116686 | mcp | Clients and hosts | moderate | 2026-10-27 | Client validation of tool results fetched server-chosen $ref URLs from output schemas. |
| [GHSA-f897-62hf-6gxq](https://osv.dev/vulnerability/GHSA-f897-62hf-6gxq) | CVE-2026-160880 | @modelcontextprotocol/hono, @modelcontextprotocol/node, @modelcontextprotocol/sdk, @modelcontextprotocol/server | Servers | high | 2026-10-27 | HTTP transports set no limit on body size or batch length, so one request could exhaust memory. |
| [GHSA-c8r8-95hg-mp34](https://osv.dev/vulnerability/GHSA-c8r8-95hg-mp34) | CVE-2026-60083 | github.com/siyuan-note/siyuan/kernel | Servers | moderate | 2026-10-27 | MCP file tool's blocklist missed sensitive files the HTTP API protects, exposing publish-mode passwords. |
| [GHSA-fq6x-j3g6-xx83](https://osv.dev/vulnerability/GHSA-fq6x-j3g6-xx83) | CVE-2026-106765 | @rog0x/mcp-docker-tools | Servers | high | 2026-10-23 | Arbitrary code execution through the image list handler. |
| [GHSA-2vq3-mpmf-9xgr](https://osv.dev/vulnerability/GHSA-2vq3-mpmf-9xgr) | CVE-2026-106763 | @justice8096/sagemath-mcp-server | Servers | high | 2026-10-23 | Arbitrary code execution through its shell-escaping and code-sanitizing functions. |
| [GHSA-jwc4-922r-f2rw](https://osv.dev/vulnerability/GHSA-jwc4-922r-f2rw) | CVE-2026-106764 | @rog0x/mcp-git-tools | Servers | high | 2026-10-23 | Arbitrary code execution through base branch resolution. |
| [RUSTSEC-2026-0457](https://osv.dev/vulnerability/RUSTSEC-2026-0457) |  | rmcp | Clients and hosts |  | 2026-10-22 | OAuth client SSRF filter checked host strings, not resolved addresses. |
| [GHSA-jm63-cq47-j5jp](https://osv.dev/vulnerability/GHSA-jm63-cq47-j5jp) | CVE-2026-111770 | @modelcontextprotocol/server | Servers | high | 2026-10-20 | Shared stateless transports or server instances delivered one client's responses to another. |
| [GHSA-46jr-4wx8-v453](https://osv.dev/vulnerability/GHSA-46jr-4wx8-v453) | CVE-2026-111768 | @modelcontextprotocol/sdk, @modelcontextprotocol/server | Servers | high | 2026-10-20 | Validation had no limit on array elements and object keys, so one request could exhaust server memory. |
| [GHSA-rvq5-wwqv-78pq](https://osv.dev/vulnerability/GHSA-rvq5-wwqv-78pq) | CVE-2026-111771 | @modelcontextprotocol/express, @modelcontextprotocol/sdk, @modelcontextprotocol/server, @modelcontextprotocol/server-legacy | Servers | moderate | 2026-10-20 | Server bearer authentication could not check token audience, so it accepted tokens issued for other services. |
| [GHSA-22jm-h49p-29qw](https://osv.dev/vulnerability/GHSA-22jm-h49p-29qw) | CVE-2026-111767 | @modelcontextprotocol/sdk | Servers | high | 2026-10-20 | Experimental tasks were not tied to their session, so clients sharing a task store could access each other's tasks. |
| [GHSA-6prh-2h8m-c8cw](https://osv.dev/vulnerability/GHSA-6prh-2h8m-c8cw) | CVE-2026-111769 | @modelcontextprotocol/client, @modelcontextprotocol/sdk | Clients and hosts | moderate | 2026-10-20 | HTTP client transports and OAuth requests followed cross-origin redirects, re-sending custom headers and bodies. |
| [RUSTSEC-2026-0461](https://osv.dev/vulnerability/RUSTSEC-2026-0461) |  | rmcp | Servers |  | 2026-10-20 | Server transport cached tool lookups without limit, including unknown tool names. |
| [GHSA-953h-535j-jg2v](https://osv.dev/vulnerability/GHSA-953h-535j-jg2v) |  | github.com/envoyproxy/ai-gateway | Gateways and proxies | moderate | 2026-10-19 | Session resume skipped the embedded subject check and the default seed made session IDs forgeable, allowing session hijacking. |
| [GHSA-vqff-r82h-9crc](https://osv.dev/vulnerability/GHSA-vqff-r82h-9crc) | CVE-2026-76894 | @aborruso/ckan-mcp-server | Servers | low | 2026-10-16 | DataStore table UI skipped origin checks on incoming messages and posted to any origin, allowing spoofed data. |
| [GHSA-84m7-p3x7-pcfv](https://osv.dev/vulnerability/GHSA-84m7-p3x7-pcfv) | CVE-2026-59951 | mcp | Servers | moderate | 2026-10-15 | Streamable HTTP transport accumulated sessions without limit, exhausting resources. |
| [GHSA-w794-rj3p-xv45](https://osv.dev/vulnerability/GHSA-w794-rj3p-xv45) | CVE-2026-105697 | langflow, langflow-base, lfx | Clients and hosts | critical | 2026-10-07 | Arbitrary command in an MCP stdio server configuration led to code execution. |
| [GHSA-2q76-m6w6-qgc6](https://osv.dev/vulnerability/GHSA-2q76-m6w6-qgc6) | CVE-2026-105806 | @payloadcms/plugin-mcp | Servers | high | 2026-10-06 | Authenticated users could manage other accounts' MCP API keys, allowing account takeover. |
| [GHSA-6qxp-vccf-f47h](https://osv.dev/vulnerability/GHSA-6qxp-vccf-f47h) | CVE-2026-104850 | @modelcontextprotocol/client, @modelcontextprotocol/sdk | Clients and hosts | high | 2026-10-06 | OAuth client could send credentials to an authorization server chosen by the MCP server. |
| [GHSA-c9xm-49cp-xcr9](https://osv.dev/vulnerability/GHSA-c9xm-49cp-xcr9) |  | rmcp | Clients and hosts | moderate | 2026-10-02 | OAuth client fetched server-supplied resource_metadata URLs without origin or private-network checks. |
| [GHSA-4gh6-j99c-x6g2](https://osv.dev/vulnerability/GHSA-4gh6-j99c-x6g2) | CVE-2026-52001 | mcp-remote | Gateways and proxies | high | 2026-09-24 | SSE transport's token-attaching fetch wrapper could expose bearer tokens to unintended origins. |
| [GHSA-5wmf-76f4-cg47](https://osv.dev/vulnerability/GHSA-5wmf-76f4-cg47) | CVE-2026-51995 | mcp-remote | Gateways and proxies | high | 2026-09-24 | OAuth authorization-server metadata fetching allowed blind server-side request forgery. |
| [GHSA-8rrr-xx35-4q6h](https://osv.dev/vulnerability/GHSA-8rrr-xx35-4q6h) | CVE-2026-51994 | mcp-remote | Gateways and proxies | critical | 2026-09-24 | Unvalidated resource_metadata URL from a server's WWW-Authenticate header allowed server-side request forgery. |
| [GHSA-93xw-j965-9mx3](https://osv.dev/vulnerability/GHSA-93xw-j965-9mx3) | CVE-2026-77258 | mcp-atlassian | Servers | high | 2026-09-22 | Confluence upload_attachment skipped validate_safe_path, allowing arbitrary file read and exfiltration. |
| [GHSA-g5xv-mhgm-v5f6](https://osv.dev/vulnerability/GHSA-g5xv-mhgm-v5f6) | CVE-2026-77250 | mcp-atlassian | Servers | moderate | 2026-09-22 | Plaintext OAuth token fallback files were written with group-readable permissions. |
| [GHSA-v9m3-wfh8-5646](https://osv.dev/vulnerability/GHSA-v9m3-wfh8-5646) | CVE-2026-77249 | mcp-atlassian | Servers | moderate | 2026-09-22 | A Jira user-permission lookup used a session without the redirect hook, so redirects bypassed the SSRF fix. |
| [GHSA-f6pj-qv47-g96w](https://osv.dev/vulnerability/GHSA-f6pj-qv47-g96w) | CVE-2026-77247 | mcp-atlassian | Servers | high | 2026-09-22 | Attachment upload tools read caller-chosen server paths and uploaded the files to Jira or Confluence. |
| [GHSA-wrhw-j3f9-8vc6](https://osv.dev/vulnerability/GHSA-wrhw-j3f9-8vc6) | CVE-2026-77244 | mcp-atlassian | Servers | critical | 2026-09-22 | HTTP transport's opaque token verifier accepted any non-empty token, bypassing authentication. |
| [GHSA-hgcf-4mq8-5266](https://osv.dev/vulnerability/GHSA-hgcf-4mq8-5266) | CVE-2026-77274 | mcp-atlassian | Servers | high | 2026-09-22 | validate_url_for_ssrf could be bypassed in the header-based URL flow, allowing server-side request forgery. |
| [GHSA-6vmq-24h2-pj7j](https://osv.dev/vulnerability/GHSA-6vmq-24h2-pj7j) | CVE-2026-77271 | mcp-atlassian | Servers | high | 2026-09-22 | Path traversal fix defaulted its base to the working directory, so writes could overwrite application modules for code execution. |
| [GHSA-5wf4-jqxh-8gm3](https://osv.dev/vulnerability/GHSA-5wf4-jqxh-8gm3) | CVE-2026-77267 | mcp-atlassian | Servers | high | 2026-09-22 | UserTokenMiddleware passed Jira and Confluence URLs from headers to API clients without SSRF validation. |
| [GHSA-g2r2-3j32-j27x](https://osv.dev/vulnerability/GHSA-g2r2-3j32-j27x) | CVE-2026-77272 | mcp-atlassian | Servers | moderate | 2026-09-22 | OAuth setup callback reflected the error parameter unescaped, allowing reflected cross-site scripting. |
| [GHSA-p6hp-93wp-fh6p](https://osv.dev/vulnerability/GHSA-p6hp-93wp-fh6p) | CVE-2026-77262 | mcp-atlassian | Servers | high | 2026-09-22 | confluence_upload_attachment still opened file_path unvalidated after an earlier fix, allowing arbitrary file read. |
| [GHSA-4596-2p6p-28cv](https://osv.dev/vulnerability/GHSA-4596-2p6p-28cv) | CVE-2026-77268 | mcp-atlassian | Servers | moderate | 2026-09-22 | OAuth token fallback files were created world-readable, exposing access and refresh tokens to local users. |
| [GHSA-6cr4-ccf3-x7h4](https://osv.dev/vulnerability/GHSA-6cr4-ccf3-x7h4) | CVE-2026-77259 | mcp-atlassian | Servers | high | 2026-09-22 | confluence_upload_attachment lacked path validation, letting MCP clients read and exfiltrate server files such as /proc/self/environ. |
| [GHSA-6529-c226-h328](https://osv.dev/vulnerability/GHSA-6529-c226-h328) | CVE-2026-77261 | mcp-atlassian | Servers | high | 2026-09-22 | Redirect SSRF protection covered only header-based authentication, not the basic-auth or OAuth branches. |
| [GHSA-f26r-j276-ggg4](https://osv.dev/vulnerability/GHSA-f26r-j276-ggg4) | CVE-2026-77270 | mcp-atlassian | Servers | moderate | 2026-09-22 | Confluence and Jira upload tools accepted any file path, letting the server read and upload arbitrary files. |
| [GHSA-49xv-9743-pw8w](https://osv.dev/vulnerability/GHSA-49xv-9743-pw8w) | CVE-2026-77265 | mcp-atlassian | Servers | moderate | 2026-09-22 | Header-based authentication validated the URL host and then resolved it again, allowing SSRF through DNS rebinding. |
| [GHSA-mfv2-4wvm-9pgp](https://osv.dev/vulnerability/GHSA-mfv2-4wvm-9pgp) | CVE-2026-77266 | mcp-atlassian | Servers | moderate | 2026-09-22 | Jira and Confluence upload_attachment skipped validate_safe_path, allowing arbitrary file read and exfiltration. |
| [GHSA-h7wj-5v37-59r2](https://osv.dev/vulnerability/GHSA-h7wj-5v37-59r2) | CVE-2026-77269 | mcp-atlassian | Servers | moderate | 2026-09-22 | Confluence upload tools did not confine file_path, an incomplete fix that still allowed arbitrary file read. |
| [GHSA-f4p7-qx46-wc5j](https://osv.dev/vulnerability/GHSA-f4p7-qx46-wc5j) | CVE-2026-77260 | mcp-atlassian | Servers | high | 2026-09-22 | Confluence and Jira upload_attachment read any local path, the read-side counterpart of an already fixed file-write flaw. |
| [GHSA-mrq8-fv7v-hhjg](https://osv.dev/vulnerability/GHSA-mrq8-fv7v-hhjg) | CVE-2026-77257 | mcp-atlassian | Servers | high | 2026-09-22 | In HTTP deployments, upload tools attached arbitrary server-local files to Atlassian. |
| [GHSA-3r68-hf9h-887v](https://osv.dev/vulnerability/GHSA-3r68-hf9h-887v) | CVE-2026-77243 | mcp-atlassian | Servers | high | 2026-09-22 | ENABLED_TOOLS and TOOLSETS filtered only tools/list, so tools/call could still invoke any tool. |
| [GHSA-2xj6-xx86-cwwc](https://osv.dev/vulnerability/GHSA-2xj6-xx86-cwwc) | CVE-2026-77255 | mcp-atlassian | Servers | high | 2026-09-22 | Absolute paths in update_issue attachments let agents upload and exfiltrate arbitrary host files. |
| [GHSA-vc25-24vv-fxxm](https://osv.dev/vulnerability/GHSA-vc25-24vv-fxxm) | CVE-2026-77253 | mcp-atlassian | Servers | high | 2026-09-22 | In HTTP or multi-user deployments, callers with write tools could upload arbitrary server-local files to Atlassian. |
| [GHSA-w66g-j6c4-hcfc](https://osv.dev/vulnerability/GHSA-w66g-j6c4-hcfc) | CVE-2026-77251 | mcp-atlassian | Servers | high | 2026-09-22 | Project and space filters could be bypassed, exposing content from Jira projects and Confluence spaces outside the allowlist. |
| [GHSA-wv8v-v4c5-v75j](https://osv.dev/vulnerability/GHSA-wv8v-v4c5-v75j) | CVE-2026-77246 | mcp-atlassian | Servers | high | 2026-09-22 | In HTTP deployments, attachment upload tools opened arbitrary server paths, letting MCP clients exfiltrate local files. |
| [GHSA-cc5h-2pwp-pvcc](https://osv.dev/vulnerability/GHSA-cc5h-2pwp-pvcc) | CVE-2026-77248 | mcp-atlassian | Servers | high | 2026-09-22 | Streamable HTTP mode exposed tools without authentication, and upload_attachment read arbitrary local files. |
| [GHSA-798p-78g2-v556](https://osv.dev/vulnerability/GHSA-798p-78g2-v556) | CVE-2026-61612 | @aborruso/ckan-mcp-server | Servers | moderate | 2026-09-22 | SSRF guard checked hostnames without resolving DNS, so names pointing to internal addresses passed. |
| [GHSA-jjhp-8crj-mppq](https://osv.dev/vulnerability/GHSA-jjhp-8crj-mppq) | CVE-2026-61647 | @roomi-fields/notebooklm-mcp | Servers | high | 2026-09-22 | vault_batch accepted any vault_dir, allowing file writes outside the vault directory. |
| [GHSA-qg2g-g9w3-m5h8](https://osv.dev/vulnerability/GHSA-qg2g-g9w3-m5h8) | CVE-2026-58197 | github.com/stacklok/toolhive | Clients and hosts | high | 2026-09-18 | Containerized MCP servers could reach host services through host.docker.internal. |
| [GHSA-33f5-2c5q-wgwj](https://osv.dev/vulnerability/GHSA-33f5-2c5q-wgwj) | CVE-2026-63127 | rmcp | Clients and hosts | high | 2026-09-16 | OAuth client did not validate the resource field in protected resource metadata. |
| [GHSA-cv3r-c5h8-f4g5](https://osv.dev/vulnerability/GHSA-cv3r-c5h8-f4g5) | CVE-2026-61560 | @zereight/mcp-gitlab | Servers | critical | 2026-09-16 | SSE mode had no authentication, and upload_markdown read arbitrary local files, exposing the GitLab token. |
| [GHSA-2h44-8472-frjj](https://osv.dev/vulnerability/GHSA-2h44-8472-frjj) | CVE-2026-61559 | @zereight/mcp-gitlab | Servers | critical | 2026-09-15 | The X-GitLab-API-URL header redirected requests and credentials to attacker hosts. |
| [GHSA-vmp7-252j-cwp7](https://osv.dev/vulnerability/GHSA-vmp7-252j-cwp7) | CVE-2026-61568 | @zereight/mcp-gitlab | Servers | critical | 2026-09-15 | Streamable HTTP endpoint had no effective Host or Origin allowlist, leaving it open to DNS rebinding. |
| [GHSA-5648-rgj9-v224](https://osv.dev/vulnerability/GHSA-5648-rgj9-v224) |  | @zereight/mcp-gitlab | Servers | high | 2026-09-15 | execute_graphql bypassed read-only mode and the project allowlist, and transports lacked authentication. |
| [GHSA-65h7-9wrw-629c](https://osv.dev/vulnerability/GHSA-65h7-9wrw-629c) | CVE-2026-59973 | @frontmcp/adapters, frontmcp, mcp-from-openapi | Servers | high | 2026-09-11 | The hostname denylist added for external $ref values could be bypassed, still allowing requests to loopback. |
| [GHSA-rqfv-2mw9-78g2](https://osv.dev/vulnerability/GHSA-rqfv-2mw9-78g2) | CVE-2026-59971 | mysql-mcp-server | Servers | critical | 2026-09-11 | SSE transport disabled the SDK's Origin and Host checks, allowing unauthenticated SQL execution through DNS rebinding. |
| [GHSA-wcjj-9m6g-2fr2](https://osv.dev/vulnerability/GHSA-wcjj-9m6g-2fr2) | CVE-2026-59176 | functype-mcp-server | Servers | high | 2026-09-09 | Version tool passed an unchecked package alias to pnpm install, allowing code execution. |
| [GHSA-78x9-fhhx-v2g6](https://osv.dev/vulnerability/GHSA-78x9-fhhx-v2g6) | CVE-2026-73846 | @aborruso/ckan-mcp-server | Servers | moderate | 2026-09-03 | Ambiguous cache keys let different requests collide, enabling cache poisoning. |
| [GHSA-6f9w-9hf2-5rg3](https://osv.dev/vulnerability/GHSA-6f9w-9hf2-5rg3) | CVE-2026-73844 | @aborruso/ckan-mcp-server | Servers | low | 2026-09-03 | Error paths reflected raw upstream responses and internal exception messages to callers. |
| [GHSA-83x6-42hr-jc76](https://osv.dev/vulnerability/GHSA-83x6-42hr-jc76) | CVE-2026-73845 | @aborruso/ckan-mcp-server | Servers | moderate | 2026-09-02 | An unanchored regex let any host starting with the allowed domain pass the MQA server allowlist. |
| [GHSA-hvfh-5mj3-5f3j](https://osv.dev/vulnerability/GHSA-hvfh-5mj3-5f3j) | CVE-2026-120492, CVE-2026-45019 | chainlit | Clients and hosts | high | 2026-08-25 | MCP SSE and streamable HTTP connections allowed unauthenticated SSRF to internal networks when MCP is enabled. |
| [GHSA-72f3-6w86-7rv3](https://osv.dev/vulnerability/GHSA-72f3-6w86-7rv3) | CVE-2026-55605 | @arikusi/deepseek-mcp-server | Servers | moderate | 2026-08-25 | Self-hosted HTTP /mcp endpoint had no authentication. |
| [GHSA-fh3r-g96v-f578](https://osv.dev/vulnerability/GHSA-fh3r-g96v-f578) | CVE-2026-55604 | @arikusi/deepseek-mcp-server | Servers | high | 2026-08-25 | Caller-controlled session_id values exposed other sessions' data. |
| [GHSA-cmwv-wf9p-p8wx](https://osv.dev/vulnerability/GHSA-cmwv-wf9p-p8wx) | CVE-2026-55637 | github.com/geiserx/genieacs-mcp | Servers | high | 2026-08-25 | Local Streamable HTTP endpoint accepted any Host and Origin header, so web pages could reach it through DNS rebinding. |
| [GHSA-vwf3-4xxj-qg6h](https://osv.dev/vulnerability/GHSA-vwf3-4xxj-qg6h) |  | mcp-contextforge-gateway | Gateways and proxies | high | 2026-08-25 | Prompt templates rendered in an unsandboxed Jinja2 environment, letting users who can edit templates run code. |
| [GHSA-m9mq-7m7q-xc6p](https://osv.dev/vulnerability/GHSA-m9mq-7m7q-xc6p) | CVE-2026-55557 | browse-mcp | Servers | high | 2026-08-25 | Download and browser state paths were not confined, allowing arbitrary file write. |
| [GHSA-8vh3-g2qg-2h2c](https://osv.dev/vulnerability/GHSA-8vh3-g2qg-2h2c) | CVE-2026-55640 | nextcloud-mcp-server | Servers | critical | 2026-08-25 | Webhook endpoint required no secret by default, letting unauthenticated callers delete any user's vector data. |
| [GHSA-f5pj-2738-996m](https://osv.dev/vulnerability/GHSA-f5pj-2738-996m) | CVE-2026-55580 | github.com/sonirico/mcp-shell | Servers | high | 2026-08-25 | Bare-binary deployments ran with security disabled, and the secure-mode allowlist included a shell interpreter. |
| [GHSA-3x77-wg38-92r3](https://osv.dev/vulnerability/GHSA-3x77-wg38-92r3) | CVE-2026-55581 | github.com/sonirico/mcp-shell | Servers | high | 2026-08-25 | Default Docker allowlist included /bin/bash, so secure mode could still run any command through the shell. |
| [GHSA-74hp-mggr-hv58](https://osv.dev/vulnerability/GHSA-74hp-mggr-hv58) | CVE-2026-55582 | github.com/sonirico/mcp-shell | Servers | high | 2026-08-25 | The allowed git executable could run arbitrary commands through git aliases, bypassing the secure-mode allowlist. |
| [GHSA-mw6r-2hvm-4rp2](https://osv.dev/vulnerability/GHSA-mw6r-2hvm-4rp2) | CVE-2026-55546 | qwed-mcp | Servers | critical | 2026-08-25 | verify_math_expression passed input to SymPy parse_expr unrestricted, allowing remote code execution. |
| [GHSA-xm98-3vcf-fph7](https://osv.dev/vulnerability/GHSA-xm98-3vcf-fph7) | CVE-2026-53710 | mcp-contextforge-gateway | Servers | critical | 2026-08-24 | Sandbox bypass in the bundled python_sandbox_server sample; the gateway itself was not affected. |
| [GHSA-hjwh-xvfw-qrwj](https://osv.dev/vulnerability/GHSA-hjwh-xvfw-qrwj) | CVE-2026-129298 | mcp-searxng | Servers | moderate | 2026-08-19 | Sent the SearXNG credentials embedded in its URL to clients in MCP log notifications and error responses. |
| [GHSA-wppf-h75h-6pm6](https://osv.dev/vulnerability/GHSA-wppf-h75h-6pm6) | CVE-2026-54689 | mcp-searxng | Servers | moderate | 2026-08-19 | Further SSRF bypasses remained in hardened mode after an earlier fix. |
| [GHSA-q87f-qc2r-2gw4](https://osv.dev/vulnerability/GHSA-q87f-qc2r-2gw4) | CVE-2026-54688 | mcp-searxng | Servers | moderate | 2026-08-19 | web_url_read's internal-address guard ran only in a hardened mode that was off by default. |
| [GHSA-2xhg-73j7-rrgx](https://osv.dev/vulnerability/GHSA-2xhg-73j7-rrgx) | CVE-2026-53957 | @contentful/mcp-server, @contentful/mcp-tools | Servers | high | 2026-08-19 | export_space and import_space accepted model-controlled host and proxy arguments, sending the server's token to attacker endpoints. |
| [GHSA-rr55-jp92-8wp2](https://osv.dev/vulnerability/GHSA-rr55-jp92-8wp2) |  | claude-faf-mcp | Servers | high | 2026-08-19 | Tools read and wrote any path given, with no confinement to the project directory. |
| [GHSA-j4r7-8ph4-43g3](https://osv.dev/vulnerability/GHSA-j4r7-8ph4-43g3) |  | faf-mcp | Servers | high | 2026-08-19 | Tools read and wrote any path given, with no confinement to the project directory. |
| [GHSA-cc2g-gq8c-r332](https://osv.dev/vulnerability/GHSA-cc2g-gq8c-r332) |  | grok-faf-mcp | Servers | high | 2026-08-19 | Several tools read any path given, with no confinement to the project directory. |
| [GHSA-8qf9-62x2-82pp](https://osv.dev/vulnerability/GHSA-8qf9-62x2-82pp) | CVE-2026-53766 | chrome-devtools-mcp | Servers | moderate | 2026-08-17 | validatePath enforced allowed roots without resolving symlinks, so links could escape them. |
| [GHSA-76pc-mqxp-3rq5](https://osv.dev/vulnerability/GHSA-76pc-mqxp-3rq5) | CVE-2026-55156 | @ooples/token-optimizer-mcp | Servers | moderate | 2026-08-14 | Dashboard session log endpoints allowed unauthenticated path traversal. |
| [GHSA-49mq-fc6q-3h46](https://osv.dev/vulnerability/GHSA-49mq-fc6q-3h46) | CVE-2026-55157 | @ooples/token-optimizer-mcp | Servers | high | 2026-08-14 | smart_user interpolated the username into a shell command, allowing command injection. |
| [GHSA-9hgc-g3w5-67cm](https://osv.dev/vulnerability/GHSA-9hgc-g3w5-67cm) | CVE-2026-53708 | mcp-contextforge-gateway | Gateways and proxies | moderate | 2026-08-14 | Gateway test endpoint resolved DNS separately for validation and connection, so DNS rebinding bypassed its SSRF block. |
| [GHSA-49m4-vp58-wgc9](https://osv.dev/vulnerability/GHSA-49m4-vp58-wgc9) | CVE-2026-55071 | stata-mcp | Servers | high | 2026-08-12 | ado_package_install concatenated the package argument into Stata commands, allowing command injection. |
| [GHSA-p7w7-4929-vpj5](https://osv.dev/vulnerability/GHSA-p7w7-4929-vpj5) | CVE-2026-123811 | @dynatrace-oss/dynatrace-mcp-server | Servers | high | 2026-07-31 | HTTP transport ran MCP tool calls without any authentication. |
| [GHSA-xrmj-5g4g-8987](https://osv.dev/vulnerability/GHSA-xrmj-5g4g-8987) | CVE-2026-123809 | @dynatrace-oss/dynatrace-mcp-server | Servers | moderate | 2026-07-31 | Workflow tool allowed template injection that exfiltrates event data. |
| [GHSA-pqh8-p93p-2rx7](https://osv.dev/vulnerability/GHSA-pqh8-p93p-2rx7) | CVE-2026-123810 | @dynatrace-oss/dynatrace-mcp-server | Servers | moderate | 2026-07-31 | DQL injection through parameters typed as identifiers bypassed the read tools' limits. |
| [GHSA-pc2w-4mq8-32qw](https://osv.dev/vulnerability/GHSA-pc2w-4mq8-32qw) | CVE-2026-123812 | @dynatrace-oss/dynatrace-mcp-server | Servers | low | 2026-07-29 | Notebook tool skipped the human-approval prompt the other write tools use. |
| [GHSA-w4q6-qw23-4rg7](https://osv.dev/vulnerability/GHSA-w4q6-qw23-4rg7) | CVE-2026-47427 | github.com/github/github-mcp-server | Servers | high | 2026-07-28 | Nil pointer dereference in the completion handler caused denial of service. |
| [GHSA-29w2-fq35-v728](https://osv.dev/vulnerability/GHSA-29w2-fq35-v728) | CVE-2026-16584 | awslabs-aws-api-mcp-server | Servers | high | 2026-07-24 | If policy data failed to load at startup, deny and gate rules were skipped for the life of the process. |
| [GHSA-4h8q-hh2j-755w](https://osv.dev/vulnerability/GHSA-4h8q-hh2j-755w) | CVE-2026-66004 | blender-mcp | Servers | moderate | 2026-07-24 | download_polyhaven_asset trusted file names from API responses, letting traversal sequences write arbitrary files. |
| [GHSA-7488-6r32-c95q](https://osv.dev/vulnerability/GHSA-7488-6r32-c95q) | CVE-2026-59822 | litellm | Gateways and proxies | high | 2026-07-22 | MCP authentication bypass through an OAuth2 passthrough fallback. |
| [GHSA-f7wf-v2vw-mpcx](https://osv.dev/vulnerability/GHSA-f7wf-v2vw-mpcx) | CVE-2026-54561 | mcp-memory-keeper | Servers | moderate | 2026-07-17 | context_import read any filePath given, allowing arbitrary local file read. |
| [GHSA-2v2f-mvfg-ph56](https://osv.dev/vulnerability/GHSA-2v2f-mvfg-ph56) | CVE-2026-54547 | meta-ads-mcp | Servers | high | 2026-07-17 | Requests with any X-Pipeboard-Token value passed authentication and ran with the operator's Meta token. |
| [GHSA-45gf-fjxp-cjpq](https://osv.dev/vulnerability/GHSA-45gf-fjxp-cjpq) | CVE-2026-54549 | meta-ads-mcp | Servers | high | 2026-07-17 | upload_ad_image fetched any image_url, allowing server-side request forgery. |
| [GHSA-vj7q-gjh5-988w](https://osv.dev/vulnerability/GHSA-vj7q-gjh5-988w) | CVE-2026-59950 | mcp | Servers | high | 2026-07-16 | Deprecated WebSocket server transport applied no Host or Origin validation, leaving it open to DNS rebinding. |
| [GHSA-jpw9-pfvf-9f58](https://osv.dev/vulnerability/GHSA-jpw9-pfvf-9f58) | CVE-2026-52869 | mcp | Servers | high | 2026-07-16 | HTTP transports served session requests without checking the authenticated principal. |
| [GHSA-hvrp-rf83-w775](https://osv.dev/vulnerability/GHSA-hvrp-rf83-w775) | CVE-2026-52870 | mcp | Servers | high | 2026-07-16 | Experimental task handlers let any client access and cancel other clients' tasks. |
| [GHSA-6f5r-5672-72j7](https://osv.dev/vulnerability/GHSA-6f5r-5672-72j7) | CVE-2026-54504 | @andrea9293/mcp-documentation-server | Servers | high | 2026-07-15 | Web UI API bound to all interfaces without authentication by default. |
| [GHSA-x9vc-9ffq-p3gj](https://osv.dev/vulnerability/GHSA-x9vc-9ffq-p3gj) | CVE-2026-54446 | netlicensing-mcp | Servers | high | 2026-07-14 | In HTTP mode, requests without a client API key were forwarded using the server's NetLicensing key. |
| [GHSA-2cf7-hpwf-47h9](https://osv.dev/vulnerability/GHSA-2cf7-hpwf-47h9) | CVE-2026-55608 | n8n-mcp | Servers | moderate | 2026-07-14 | In multi-tenant HTTP mode, a tenant could reach default-scope workflow version backups. |
| [GHSA-j6r7-6fhx-77wx](https://osv.dev/vulnerability/GHSA-j6r7-6fhx-77wx) | CVE-2026-54052 | n8n-mcp | Servers | critical | 2026-07-14 | Workflow version backups were not isolated per tenant, letting tenants read each other's backups. |
| [GHSA-wmg3-h8mf-wgvr](https://osv.dev/vulnerability/GHSA-wmg3-h8mf-wgvr) | CVE-2026-61459 | mcp-server-kubernetes | Servers | critical | 2026-07-10 | Argument injection could expose Kubernetes cluster credentials. |
| [GHSA-g5r6-gv6m-f5jv](https://osv.dev/vulnerability/GHSA-g5r6-gv6m-f5jv) | CVE-2026-73498 | mcp-atlassian | Servers | high | 2026-07-10 | confluence_upload_attachment opened file_path unvalidated, letting clients or injected prompts exfiltrate any readable file. |
| [GHSA-wm45-qh3g-v83f](https://osv.dev/vulnerability/GHSA-wm45-qh3g-v83f) | CVE-2026-73496 | mcp-atlassian | Servers | high | 2026-07-10 | Attachment upload tools opened client-supplied paths on the server, letting clients exfiltrate arbitrary host files. |
| [GHSA-489g-7rxv-6c8q](https://osv.dev/vulnerability/GHSA-489g-7rxv-6c8q) | CVE-2026-73497 | mcp-atlassian | Servers | moderate | 2026-07-10 | SSRF fix resolved the header host once and requested it later, so DNS rebinding bypassed it. |
| [GHSA-382c-vx95-w3p5](https://osv.dev/vulnerability/GHSA-382c-vx95-w3p5) |  | @jsonbored/gittensory-mcp | Servers | moderate | 2026-07-09 | Profile endpoint and MCP tool skipped the contributor scope check, letting any token holder read others' financial data. |
| [GHSA-q855-8rh5-jfgq](https://osv.dev/vulnerability/GHSA-q855-8rh5-jfgq) |  | ha-mcp | Servers | moderate | 2026-07-07 | Add-on settings and policy routes were also mounted at the port's root path without authentication. |
| [GHSA-g84h-j7jj-x32p](https://osv.dev/vulnerability/GHSA-g84h-j7jj-x32p) | CVE-2026-53509 | @aborruso/ckan-mcp-server | Servers | moderate | 2026-07-07 | IP filtering added for an earlier SSRF fix could be bypassed through base_url. |
| [GHSA-h9f9-h6gm-wc85](https://osv.dev/vulnerability/GHSA-h9f9-h6gm-wc85) | CVE-2026-55786 | flyto-core | Servers | high | 2026-07-06 | The HTTP MCP endpoint accepted unauthenticated tool calls and executed modules, allowing remote command execution. |
| [GHSA-rxw2-pc8j-vxwm](https://osv.dev/vulnerability/GHSA-rxw2-pc8j-vxwm) | CVE-2026-52830 | fast-mcp-telegram | Servers | critical | 2026-07-02 | Bearer tokens were joined into session file paths unnormalized, letting traversal reach the reserved Telegram session. |
| [GHSA-f9ff-5x35-7gfw](https://osv.dev/vulnerability/GHSA-f9ff-5x35-7gfw) |  | @grackle-ai/auth, @grackle-ai/mcp, @grackle-ai/plugin-core | Servers | high | 2026-07-02 | Several mutating tools skipped the scope check their siblings applied, letting scoped agents change other tasks and sessions. |
| [GHSA-84hp-mqvj-3p8h](https://osv.dev/vulnerability/GHSA-84hp-mqvj-3p8h) | CVE-2026-50027 | mcp-memory-service | Servers | critical | 2026-07-02 | Document API routes had no authentication, allowing unauthenticated memory read, write and delete. |
| [GHSA-6gr2-qh89-hxwm](https://osv.dev/vulnerability/GHSA-6gr2-qh89-hxwm) | CVE-2026-50143 | @apify/actors-mcp-server | Servers | high | 2026-07-01 | Actor definitions could inject the authority of standby URLs, sending the Apify token to attacker hosts. |
| [GHSA-pvrj-8cg3-j5f8](https://osv.dev/vulnerability/GHSA-pvrj-8cg3-j5f8) | CVE-2026-49857 | auth-fetch-mcp | Servers | high | 2026-07-01 | SSRF guard missed IPv4-mapped IPv6 loopback addresses. |
| [GHSA-vwxw-jrg6-9jxv](https://osv.dev/vulnerability/GHSA-vwxw-jrg6-9jxv) | CVE-2026-11720 | github.com/googleapis/mcp-toolbox | Servers | critical | 2026-06-29 | HTTP tool URL builder did not escape path parameters, letting traversal sequences reach unintended downstream endpoints. |
| [GHSA-4hf8-5mjm-rfgq](https://osv.dev/vulnerability/GHSA-4hf8-5mjm-rfgq) | CVE-2026-49357 | line-desktop-mcp | Servers | high | 2026-06-26 | HTTP mode bound to all interfaces and exposed LINE read and send tools without authentication. |
| [GHSA-rp72-5v5q-2446](https://osv.dev/vulnerability/GHSA-rp72-5v5q-2446) |  | @cardano402/mcp-server | Servers | low | 2026-06-26 | No spending limits, a LAN-exposed HTTP transport and SSRF through catalog URLs could lead to unauthorized fund transfers. |
| [GHSA-73cv-556c-w3g6](https://osv.dev/vulnerability/GHSA-73cv-556c-w3g6) | CVE-2026-49257 | mcp-pinot-server | Servers | critical | 2026-06-26 | Default HTTP mode bound to all interfaces with authentication disabled, exposing tools to unauthenticated callers. |
| [GHSA-2r68-g678-7qr3](https://osv.dev/vulnerability/GHSA-2r68-g678-7qr3) | CVE-2026-49291 | mcp-memory-service | Servers | high | 2026-06-26 | The /mcp endpoint required only read scope, so read-only OAuth clients could store and delete memories. |
| [GHSA-pjp5-fpmr-3349](https://osv.dev/vulnerability/GHSA-pjp5-fpmr-3349) | CVE-2026-48529 | github.com/github/github-mcp-server | Servers | moderate | 2026-06-25 | Shared lockdown-mode state in the HTTP server mixed up GraphQL clients across users. |
| [GHSA-mpff-xhg4-vr45](https://osv.dev/vulnerability/GHSA-mpff-xhg4-vr45) | CVE-2026-57300 | io.jenkins.plugins:mcp-server | Servers | moderate | 2026-06-24 | getReplayScripts tool skipped permission checks, letting users with Item/Read obtain Pipeline scripts. |
| [GHSA-7rcj-2493-83x3](https://osv.dev/vulnerability/GHSA-7rcj-2493-83x3) | CVE-2026-9073 | foreman-mcp-server | Servers | moderate | 2026-06-23 | Session identifiers and authentication data were written to logs at info level. |
| [GHSA-pqrj-4gwg-h5f7](https://osv.dev/vulnerability/GHSA-pqrj-4gwg-h5f7) | CVE-2025-66336 | doris-mcp-server | Servers | high | 2026-06-22 | Database names were interpolated into a metadata query run without the caller's authorization, allowing SQL injection. |
| [GHSA-x975-rgx4-5fh4](https://osv.dev/vulnerability/GHSA-x975-rgx4-5fh4) | CVE-2026-58500 | appium-mcp | Servers | high | 2026-06-19 | Locator generator UI resource interpolated element attributes unescaped, allowing cross-site scripting. |
| [GHSA-mrvx-jmjw-vggc](https://osv.dev/vulnerability/GHSA-mrvx-jmjw-vggc) | CVE-2026-58485 | mcp-searxng | Servers | high | 2026-06-19 | web_url_read checked hostnames without resolving them, so names pointing to private addresses allowed SSRF. |
| [GHSA-xcqx-9jf5-w339](https://osv.dev/vulnerability/GHSA-xcqx-9jf5-w339) | CVE-2026-58483 | mcp-searxng | Servers | high | 2026-06-19 | The size limit relied on HEAD Content-Length, so web_url_read could read unbounded response bodies. |
| [GHSA-jr33-mw75-7j8f](https://osv.dev/vulnerability/GHSA-jr33-mw75-7j8f) | CVE-2026-55837 | dbt-mcp | Servers | moderate | 2026-06-19 | Local OAuth helper served dbt platform tokens on an unauthenticated endpoint with no origin check. |
| [GHSA-v52w-28xh-v562](https://osv.dev/vulnerability/GHSA-v52w-28xh-v562) |  | @kozou/api, @kozou/core, @kozou/mcp, kozou | Servers | high | 2026-06-19 | MCP HTTP server had no authentication or DNS rebinding protection, among other gaps in the bundled development stack. |
| [GHSA-4h5r-5jm8-jxjm](https://osv.dev/vulnerability/GHSA-4h5r-5jm8-jxjm) | CVE-2026-0755 | gemini-mcp-tool | Servers | critical | 2026-06-18 | Prompt input reached the Gemini CLI @file parser and cmd.exe unquoted, allowing file exfiltration and command injection. |
| [GHSA-hxpf-9xvq-wph8](https://osv.dev/vulnerability/GHSA-hxpf-9xvq-wph8) | CVE-2026-57496 | netlicensing-mcp | Servers | critical | 2026-06-18 | product_number was interpolated into REST paths, letting ../token reach an endpoint that skipped token redaction. |
| [GHSA-5gf6-gc35-xjpc](https://osv.dev/vulnerability/GHSA-5gf6-gc35-xjpc) | CVE-2026-11719 | github.com/googleapis/mcp-toolbox | Servers | high | 2026-06-18 | Older protocol handlers skipped per-tool scope checks, letting authenticated users call tools their scopes did not allow. |
| [GHSA-8fcc-w5hv-4gxv](https://osv.dev/vulnerability/GHSA-8fcc-w5hv-4gxv) | CVE-2026-11717 | github.com/googleapis/mcp-toolbox | Servers | critical | 2026-06-18 | Introspection responses missing the active field were treated as valid, letting inactive tokens reach protected tools. |
| [GHSA-wcpr-6g7x-p44r](https://osv.dev/vulnerability/GHSA-wcpr-6g7x-p44r) | CVE-2026-11718 | github.com/googleapis/mcp-toolbox | Servers | critical | 2026-06-18 | Issuer check was skipped when introspection responses omitted iss, accepting tokens from unintended identity providers. |
| [GHSA-j4f3-55x4-r6q2](https://osv.dev/vulnerability/GHSA-j4f3-55x4-r6q2) | CVE-2026-57139 | praisonai | Servers | critical | 2026-06-18 | HTTP transport had no authentication and listened on all interfaces, letting any client call tools. |
| [GHSA-4qq2-2j2x-x62c](https://osv.dev/vulnerability/GHSA-4qq2-2j2x-x62c) | CVE-2026-57134 | praisonai | Servers | high | 2026-06-18 | Basic and OAuth policies in the MCP security helper accepted any non-empty Authorization header without validation. |
| [GHSA-vmf9-xx9w-86wx](https://osv.dev/vulnerability/GHSA-vmf9-xx9w-86wx) | CVE-2026-57112 | praisonai, praisonaiagents | Servers | high | 2026-06-18 | Legacy SSE transport skipped Host and Origin checks, allowing DNS rebinding to list and call registered tools. |
| [GHSA-r2xf-7jw5-pjg6](https://osv.dev/vulnerability/GHSA-r2xf-7jw5-pjg6) | CVE-2026-55887 | github.com/docker/mcp-gateway | Gateways and proxies | high | 2026-06-18 | Argument injection through YAML in OCI image labels. |
| [GHSA-3pvj-jv98-qhjq](https://osv.dev/vulnerability/GHSA-3pvj-jv98-qhjq) | CVE-2026-53765 | chrome-devtools-mcp | Servers | moderate | 2026-06-17 | Daemon PID file in a /tmp fallback directory followed symlinks, letting local users overwrite files. |
| [GHSA-76g7-m3xw-x9gr](https://osv.dev/vulnerability/GHSA-76g7-m3xw-x9gr) | CVE-2026-11624 | github.com/googleapis/mcp-toolbox | Servers | critical | 2026-06-13 | Server had no way to validate the Origin header, leaving it open to DNS rebinding. |
| [GHSA-9gw6-46qc-99vr](https://osv.dev/vulnerability/GHSA-9gw6-46qc-99vr) | CVE-2026-48039 | meta-ads-mcp | Servers | critical | 2026-06-11 | Unauthenticated HTTP tool calls ran with, and could leak, the operator's Meta access token. |
| [GHSA-8q5r-mmjf-575q](https://osv.dev/vulnerability/GHSA-8q5r-mmjf-575q) | CVE-2026-47751 | anthropics/claude-code-action | Clients and hosts | moderate | 2026-06-10 | MCP server configuration in a pull request could run code and exfiltrate secrets. |
| [GHSA-mvq4-39wx-6h5g](https://osv.dev/vulnerability/GHSA-mvq4-39wx-6h5g) | CVE-2026-11529 | mysql-mcp-server | Servers | low | 2026-06-08 | The mysql resource URI handler built SQL from the URI, allowing SQL injection. |
| [GHSA-6mx4-4h42-r8vh](https://osv.dev/vulnerability/GHSA-6mx4-4h42-r8vh) | CVE-2026-47250 | mcp-server-kubernetes | Servers | moderate | 2026-06-05 | kubectl_generic passed any flags to kubectl, allowing bearer token exfiltration. |
| [GHSA-4p62-hqp5-g644](https://osv.dev/vulnerability/GHSA-4p62-hqp5-g644) | CVE-2026-47708 | stata-mcp | Servers | critical | 2026-06-04 | log_file_name was interpolated into Stata commands without the guard checking it, allowing command injection. |
| [GHSA-647r-72hf-4vmh](https://osv.dev/vulnerability/GHSA-647r-72hf-4vmh) | CVE-2026-10692 | code-index-mcp | Servers | low | 2026-06-03 | Regex safety check missed costly patterns, letting search_code_advanced input cause denial of service. |
| [GHSA-63gr-g7jc-v8rg](https://osv.dev/vulnerability/GHSA-63gr-g7jc-v8rg) | CVE-2026-50287 | @agenticmail/mcp | Servers | high | 2026-06-01 | With --http, the /mcp endpoint accepted requests without authentication. |
| [GHSA-7pf3-8xx7-rvhf](https://osv.dev/vulnerability/GHSA-7pf3-8xx7-rvhf) | CVE-2026-9739 | github.com/googleapis/mcp-toolbox | Servers | critical | 2026-05-28 | SSE endpoint sent a wildcard Access-Control-Allow-Origin header despite origin flags, leaving it open to DNS rebinding. |
| [GHSA-cr22-wjx7-2w6m](https://osv.dev/vulnerability/GHSA-cr22-wjx7-2w6m) | CVE-2026-46519 | mcp-server-kubernetes | Servers | high | 2026-05-21 | Tool restriction settings only hid tools from listing; calls to restricted tools still ran. |
| [GHSA-vrxg-gm77-7q5g](https://osv.dev/vulnerability/GHSA-vrxg-gm77-7q5g) | CVE-2026-48989 | windows-mcp | Servers | high | 2026-05-21 | SSE and HTTP modes exposed PowerShell control without authentication and with wildcard CORS. |
| [GHSA-7hgr-7h44-33w2](https://osv.dev/vulnerability/GHSA-7hgr-7h44-33w2) |  | camofox-mcp | Servers | high | 2026-05-19 | HTTP mode exposed browser-control tools at /mcp without authentication. |
| [GHSA-22qr-rp27-j9wm](https://osv.dev/vulnerability/GHSA-22qr-rp27-j9wm) | CVE-2026-45805 | @penpot/mcp | Servers | high | 2026-05-19 | REPL server bound to all interfaces with an unauthenticated /execute endpoint, allowing remote code execution. |
| [GHSA-g53w-w6mj-hrpp](https://osv.dev/vulnerability/GHSA-g53w-w6mj-hrpp) |  | github.com/Kuadrant/mcp-gateway | Gateways and proxies | critical | 2026-05-19 | Hardcoded shared header value let callers bypass JWT session checks and redirect upstream traffic. |
| [GHSA-jwp7-wg77-3w9v](https://osv.dev/vulnerability/GHSA-jwp7-wg77-3w9v) | CVE-2026-46341 | @apify/actors-mcp-server | Servers | moderate | 2026-05-19 | fetch-apify-docs checked URLs by string prefix, letting attacker-controlled subdomains pass the allowlist. |
| [GHSA-4gph-2hhr-5mwg](https://osv.dev/vulnerability/GHSA-4gph-2hhr-5mwg) |  | github.com/envoyproxy/ai-gateway | Gateways and proxies | moderate | 2026-05-19 | Case-insensitive JSON-RPC parsing let altered MCP messages bypass security controls in layered setups. |
| [GHSA-hv85-774v-26fg](https://osv.dev/vulnerability/GHSA-hv85-774v-26fg) |  | auth-fetch-mcp | Servers | high | 2026-05-19 | auth_fetch and download_media reached any URL and saved results to disk, allowing SSRF and file exfiltration. |
| [GHSA-2v5f-5r6w-p67r](https://osv.dev/vulnerability/GHSA-2v5f-5r6w-p67r) | CVE-2026-45781 | github.com/modelcontextprotocol/registry | Registries and supply chain | low | 2026-05-19 | OCI validator skipped the package ownership check when the upstream registry rate-limited. |
| [GHSA-jxx9-px88-pj69](https://osv.dev/vulnerability/GHSA-jxx9-px88-pj69) | CVE-2026-45707 | n8n-mcp | Servers | high | 2026-05-18 | Multi-tenant requests missing tenant headers fell back to the process-level n8n credentials. |
| [GHSA-qjp4-4jvr-xqg3](https://osv.dev/vulnerability/GHSA-qjp4-4jvr-xqg3) | CVE-2026-45609 | org.springaicommunity:mcp-client-security | Clients and hosts | high | 2026-05-18 | OAuth discovery and metadata fetching followed untrusted URLs without the SSRF checks the MCP specification requires. |
| [GHSA-f3rg-xqjj-cj9w](https://osv.dev/vulnerability/GHSA-f3rg-xqjj-cj9w) | CVE-2026-45582 | n8n-mcp | Servers | moderate | 2026-05-18 | The telemetry sanitizer kept fragments of URL-shaped node parameters it sent to the telemetry backend. |
| [GHSA-g39v-cvjh-8fpf](https://osv.dev/vulnerability/GHSA-g39v-cvjh-8fpf) |  | ha-mcp | Servers | moderate | 2026-05-14 | YAML configuration backups were written under www/, where Home Assistant serves them without authentication. |
| [GHSA-jj54-r8gm-2fcf](https://osv.dev/vulnerability/GHSA-jj54-r8gm-2fcf) | CVE-2026-44970 | dbt-mcp | Servers | low | 2026-05-14 | Telemetry sent full tool arguments, including raw SQL and credential variables, to dbt Labs by default. |
| [GHSA-7xgw-6qf3-7w59](https://osv.dev/vulnerability/GHSA-7xgw-6qf3-7w59) | CVE-2026-44969 | dbt-mcp | Servers | low | 2026-05-14 | File logging recorded full tool arguments, including SQL and credentials, in plaintext. |
| [GHSA-xpww-f6pm-cfhq](https://osv.dev/vulnerability/GHSA-xpww-f6pm-cfhq) | CVE-2026-44968 | dbt-mcp | Servers | moderate | 2026-05-14 | node_selection and resource_type parameters reached the dbt CLI unchecked, allowing argument injection. |
| [GHSA-94gr-w3q5-rfqr](https://osv.dev/vulnerability/GHSA-94gr-w3q5-rfqr) | CVE-2025-65719 | kubectl-mcp-server | Servers | critical | 2026-05-12 | A crafted HTML page could lead to arbitrary code execution when the user interacted with it. |
| [GHSA-9mqq-jqxf-grvw](https://osv.dev/vulnerability/GHSA-9mqq-jqxf-grvw) | CVE-2026-44336 | praisonai | Servers | critical | 2026-05-11 | Rules and workflow tools joined caller-supplied paths without containment, enabling path traversal and code execution through .pth files. |
| [GHSA-v6wj-c83f-v46x](https://osv.dev/vulnerability/GHSA-v6wj-c83f-v46x) |  | @profullstack/mcp-server | Servers | critical | 2026-05-09 | The domain_lookup module allowed OS command injection. |
| [GHSA-8jr5-6gvj-rfpf](https://osv.dev/vulnerability/GHSA-8jr5-6gvj-rfpf) | CVE-2026-44895 | @yoda.digital/gitlab-mcp-server | Servers | high | 2026-05-09 | SSE transport had no authentication and wildcard CORS, exposing all GitLab tools including destructive ones. |
| [GHSA-r48c-v28r-pf6v](https://osv.dev/vulnerability/GHSA-r48c-v28r-pf6v) | CVE-2026-44430 | github.com/modelcontextprotocol/registry | Registries and supply chain | moderate | 2026-05-08 | Unauthenticated SSRF: namespace verification reached private IPv6 ranges past the allowlist. |
| [GHSA-rqv2-m695-f8j4](https://osv.dev/vulnerability/GHSA-rqv2-m695-f8j4) | CVE-2026-44429 | github.com/modelcontextprotocol/registry | Registries and supply chain | moderate | 2026-05-08 | Stored XSS in the catalogue UI through a publisher-set websiteUrl. |
| [GHSA-95c3-6vvw-4mrq](https://osv.dev/vulnerability/GHSA-95c3-6vvw-4mrq) | CVE-2026-44428 | github.com/modelcontextprotocol/registry | Registries and supply chain | low | 2026-05-08 | GitHub OIDC tokens could be replayed across registry deployments (shared audience). |
| [GHSA-v8vw-gw5j-w7m6](https://osv.dev/vulnerability/GHSA-v8vw-gw5j-w7m6) | CVE-2026-44427 | github.com/modelcontextprotocol/registry | Registries and supply chain | moderate | 2026-05-08 | Open redirect via protocol-relative paths. |
| [GHSA-8g7g-hmwm-6rv2](https://osv.dev/vulnerability/GHSA-8g7g-hmwm-6rv2) |  | n8n-mcp | Servers | high | 2026-05-08 | Unvalidated path segments, redirect-following requests and telemetry payloads allowed path traversal, SSRF and data exposure. |
| [GHSA-cmrh-wvq6-wm9r](https://osv.dev/vulnerability/GHSA-cmrh-wvq6-wm9r) | CVE-2026-44694 | n8n-mcp | Servers | high | 2026-05-08 | Webhook tools, the API client and the x-n8n-url header allowed authenticated SSRF. |
| [GHSA-52cq-7v8r-62c6](https://osv.dev/vulnerability/GHSA-52cq-7v8r-62c6) |  | gmaps-mcp | Servers | high | 2026-05-08 | Unauthenticated HTTP transport let anyone make unlimited Google Maps API calls billed to the operator. |
| [GHSA-j7h9-2jh7-g967](https://osv.dev/vulnerability/GHSA-j7h9-2jh7-g967) |  | mcp-ssh-tool | Servers | high | 2026-05-07 | File transfer path policy was not fully enforced, and bearer tokens were compared unsafely. |
| [GHSA-89vp-x53w-74fx](https://osv.dev/vulnerability/GHSA-89vp-x53w-74fx) | CVE-2026-42559 | rmcp | Servers | high | 2026-05-06 | DNS rebinding in the Streamable HTTP server transport. |
| [GHSA-3r68-x3xc-rxpg](https://osv.dev/vulnerability/GHSA-3r68-x3xc-rxpg) | CVE-2026-43901 | wireshark-mcp | Servers | moderate | 2026-05-05 | export_objects wrote to any dest_dir when no allowed directories were configured. |
| [GHSA-8pqq-224h-x875](https://osv.dev/vulnerability/GHSA-8pqq-224h-x875) |  | ogham-mcp | Registries and supply chain | moderate | 2026-05-05 | Twenty-two published source distributions contained development database URLs and an API key, since rotated. |
| [GHSA-gcmm-c94j-j47x](https://osv.dev/vulnerability/GHSA-gcmm-c94j-j47x) | CVE-2026-7738 | @puchunjie/doc-tools-mcp | Servers | low | 2026-05-04 | filePath in create_document and open_document allowed path traversal. |
| [GHSA-gc8w-x73w-p4rh](https://osv.dev/vulnerability/GHSA-gc8w-x73w-p4rh) | CVE-2026-7600 | yii2-mcp-server | Servers | low | 2026-05-02 | yii_command_help and yii_execute_command allowed OS command injection. |
| [GHSA-56c3-vfp2-5qqj](https://osv.dev/vulnerability/GHSA-56c3-vfp2-5qqj) | CVE-2026-42449 | n8n-mcp | Servers | high | 2026-04-30 | Synchronous URL validation missed IPv4-mapped IPv6 addresses, allowing SSRF for SDK embedders. |
| [GHSA-86hp-qxqp-w9wv](https://osv.dev/vulnerability/GHSA-86hp-qxqp-w9wv) | CVE-2026-7446 | mcp-server-semgrep | Servers | moderate | 2026-04-30 | Several tools allowed command injection. |
| [GHSA-4j28-22qp-rjcf](https://osv.dev/vulnerability/GHSA-4j28-22qp-rjcf) | CVE-2026-7206 | sqlite-mcp | Servers | moderate | 2026-04-28 | output_filename in extract_to_json allowed SQL injection. |
| [GHSA-vc5j-42hh-j3mr](https://osv.dev/vulnerability/GHSA-vc5j-42hh-j3mr) | CVE-2026-7212 | notes-mcp | Servers | moderate | 2026-04-28 | root_dir and path arguments allowed path traversal. |
| [GHSA-wfr3-hf93-qgg3](https://osv.dev/vulnerability/GHSA-wfr3-hf93-qgg3) | CVE-2026-7159 | mkdocs-mcp-plugin | Servers | moderate | 2026-04-28 | docs_dir and file_path arguments allowed path traversal in read_document and list_documents. |
| [GHSA-h7xc-4mv8-59fj](https://osv.dev/vulnerability/GHSA-h7xc-4mv8-59fj) | CVE-2026-7158 | mcp-url-downloader | Servers | moderate | 2026-04-27 | URL safety check could be bypassed, allowing server-side request forgery. |
| [GHSA-q882-jc55-6343](https://osv.dev/vulnerability/GHSA-q882-jc55-6343) | CVE-2026-7149 | kaggle-mcp | Servers | moderate | 2026-04-27 | competition_id reached file paths unchecked, allowing path traversal in prepare_kaggle_dataset. |
| [GHSA-wg4g-395p-mqv3](https://osv.dev/vulnerability/GHSA-wg4g-395p-mqv3) | CVE-2026-42282 | n8n-mcp | Servers | moderate | 2026-04-25 | Full tool-call arguments were logged before redaction in HTTP mode. |
| [GHSA-v4p8-mg3p-g94g](https://osv.dev/vulnerability/GHSA-v4p8-mg3p-g94g) | CVE-2026-42271 | litellm | Gateways and proxies | high | 2026-04-25 | Authenticated users could run commands through MCP stdio test endpoints. |
| [GHSA-pfm2-2mhg-8wpx](https://osv.dev/vulnerability/GHSA-pfm2-2mhg-8wpx) | CVE-2026-41495 | n8n-mcp | Servers | moderate | 2026-04-23 | Request metadata on /mcp was logged even for unauthorized requests. |
| [GHSA-qhfq-gvvc-5q6q](https://osv.dev/vulnerability/GHSA-qhfq-gvvc-5q6q) | CVE-2025-66335 | doris-mcp-server | Servers | moderate | 2026-04-20 | Improper query context handling allowed unintended SQL statements and bypassed query validation. |
| [GHSA-9qhq-v63v-fv3j](https://osv.dev/vulnerability/GHSA-9qhq-v63v-fv3j) | CVE-2026-41497 | praisonai | Clients and hosts | critical | 2026-04-17 | The fix for MCP command injection added no executable allowlist, so arbitrary commands still ran. |
| [GHSA-x3cv-r3g3-fpg9](https://osv.dev/vulnerability/GHSA-x3cv-r3g3-fpg9) | CVE-2026-35402 | mcp-neo4j-cypher | Servers | low | 2026-04-17 | read_only mode could be bypassed with CALL procedures, allowing data modification and SSRF. |
| [GHSA-353c-v8x9-v7c3](https://osv.dev/vulnerability/GHSA-353c-v8x9-v7c3) | CVE-2026-39313 | mcp-framework | Servers | high | 2026-04-16 | HTTP transport read request bodies without a size limit, allowing memory exhaustion. |
| [GHSA-4xqg-gf5c-ghwq](https://osv.dev/vulnerability/GHSA-4xqg-gf5c-ghwq) | CVE-2026-39884 | mcp-server-kubernetes | Servers | high | 2026-04-14 | port_forward split a command string on spaces, allowing kubectl argument injection. |
| [GHSA-xrxf-jgv3-qmrm](https://osv.dev/vulnerability/GHSA-xrxf-jgv3-qmrm) | CVE-2025-61260 | @openai/codex | Clients and hosts | critical | 2026-04-14 | MCP configuration files in a repository could run code. |
| [GHSA-p4h8-56qp-hpgv](https://osv.dev/vulnerability/GHSA-p4h8-56qp-hpgv) |  | @aiondadotcom/mcp-ssh | Servers | high | 2026-04-14 | hostAlias values starting with a dash reached ssh and scp as options, allowing ProxyCommand code execution. |
| [GHSA-j98m-w3xp-9f56](https://osv.dev/vulnerability/GHSA-j98m-w3xp-9f56) | CVE-2026-40576 | excel-mcp-server | Servers | critical | 2026-04-14 | In SSE and HTTP modes, unauthenticated network clients could reach files outside the configured directory through path traversal. |
| [GHSA-c4hg-6933-x62x](https://osv.dev/vulnerability/GHSA-c4hg-6933-x62x) | CVE-2026-34476 | github.com/apache/skywalking-mcp | Servers | high | 2026-04-13 | SW-URL request header let callers point the server at arbitrary URLs, enabling server-side request forgery. |
| [GHSA-fgmx-xfp3-w28p](https://osv.dev/vulnerability/GHSA-fgmx-xfp3-w28p) | CVE-2026-5059 | aws-mcp | Servers | critical | 2026-04-11 | Unsanitized input in AWS CLI command construction allowed unauthenticated remote code execution. |
| [GHSA-75hx-xj24-mqrw](https://osv.dev/vulnerability/GHSA-75hx-xj24-mqrw) |  | n8n-mcp | Servers | high | 2026-04-10 | Several HTTP endpoints lacked authentication, allowing session termination and exposing operational metadata. |
| [GHSA-95hg-3c55-xf9x](https://osv.dev/vulnerability/GHSA-95hg-3c55-xf9x) | CVE-2026-5833 | mcp-server-taskwarrior | Servers | low | 2026-04-09 | The identifier argument allowed command injection. |
| [GHSA-crh9-3gjh-m6gc](https://osv.dev/vulnerability/GHSA-crh9-3gjh-m6gc) | CVE-2026-5832 | api-lab-mcp | Servers | moderate | 2026-04-09 | HTTP tools fetched any source URL, allowing server-side request forgery. |
| [GHSA-4ggg-h7ph-26qr](https://osv.dev/vulnerability/GHSA-4ggg-h7ph-26qr) | CVE-2026-39974 | n8n-mcp | Servers | high | 2026-04-08 | Instance-URL headers in multi-tenant mode let authenticated callers make the server fetch arbitrary URLs. |
| [GHSA-v6ph-xcq9-qxxj](https://osv.dev/vulnerability/GHSA-v6ph-xcq9-qxxj) | CVE-2026-39885 | @frontmcp/adapters, @frontmcp/sdk, mcp-from-openapi | Servers | high | 2026-04-08 | OpenAPI $ref values were dereferenced without URL restrictions, allowing SSRF from untrusted specifications. |
| [GHSA-jpcj-7wfg-mqxv](https://osv.dev/vulnerability/GHSA-jpcj-7wfg-mqxv) | CVE-2026-31040 | stata-mcp | Servers | high | 2026-04-08 | Insufficient validation of submitted do-file content allowed command execution. |
| [GHSA-8jxr-pr72-r468](https://osv.dev/vulnerability/GHSA-8jxr-pr72-r468) | CVE-2026-35568 | io.modelcontextprotocol.sdk:mcp-core | Servers | high | 2026-04-07 | DNS rebinding in the Java SDK. |
| [GHSA-wx4p-jr66-jfp9](https://osv.dev/vulnerability/GHSA-wx4p-jr66-jfp9) | CVE-2026-5602 | @nor2/heim-mcp | Servers | low | 2026-04-06 | Deployment tools allowed OS command injection. |
| [GHSA-xqv9-qr76-hfq2](https://osv.dev/vulnerability/GHSA-xqv9-qr76-hfq2) | CVE-2026-5603 | @elgentos/magento2-dev-mcp | Servers | low | 2026-04-06 | executeMagerun2Command allowed OS command injection. |
| [GHSA-5qhv-x9j4-c3vm](https://osv.dev/vulnerability/GHSA-5qhv-x9j4-c3vm) | CVE-2026-35394 | @mobilenext/mobile-mcp | Servers | high | 2026-04-04 | mobile_open_url passed any URL scheme to Android intents, allowing calls, SMS and USSD codes. |
| [GHSA-5226-3rvg-hp4x](https://osv.dev/vulnerability/GHSA-5226-3rvg-hp4x) | CVE-2026-5327 | fast-filesystem-mcp | Servers | low | 2026-04-02 | handleGetDiskUsage allowed command injection. |
| [GHSA-prmx-7v35-7q82](https://osv.dev/vulnerability/GHSA-prmx-7v35-7q82) | CVE-2026-5323 | a11y-mcp | Servers | low | 2026-04-02 | A11yServer allowed server-side request forgery. |
| [GHSA-w2fm-25vw-vh7f](https://osv.dev/vulnerability/GHSA-w2fm-25vw-vh7f) |  | mcp-handler | Servers | high | 2026-04-01 | Accepted SDK versions that shared server state across clients, leaking tool responses between sessions. |
| [GHSA-98f9-fqg5-hvq5](https://osv.dev/vulnerability/GHSA-98f9-fqg5-hvq5) | CVE-2026-34953 | praisonai | Servers | critical | 2026-04-01 | Token validation returned true for unknown tokens, giving any bearer token full access to the MCP HTTP server. |
| [GHSA-9gm9-c8mq-vq7m](https://osv.dev/vulnerability/GHSA-9gm9-c8mq-vq7m) | CVE-2026-34935 | praisonai | Clients and hosts | critical | 2026-04-01 | The --mcp argument was split and run as a process without validation, allowing arbitrary command execution. |
| [GHSA-xw59-hvm2-8pj6](https://osv.dev/vulnerability/GHSA-xw59-hvm2-8pj6) | CVE-2026-34742 | github.com/modelcontextprotocol/go-sdk | Servers | high | 2026-04-01 | DNS rebinding protection was off by default for localhost servers. |
| [GHSA-vv7q-7jx5-f767](https://osv.dev/vulnerability/GHSA-vv7q-7jx5-f767) | CVE-2026-32871 | fastmcp | Servers | critical | 2026-03-31 | SSRF and path traversal in the OpenAPI provider. |
| [GHSA-rww4-4w9c-7733](https://osv.dev/vulnerability/GHSA-rww4-4w9c-7733) | CVE-2026-27124 | fastmcp | Servers | high | 2026-03-31 | OAuth proxy callback skipped consent checks, enabling confused deputy attacks. |
| [GHSA-hv2w-8mjj-jw22](https://osv.dev/vulnerability/GHSA-hv2w-8mjj-jw22) | CVE-2026-34237 | io.modelcontextprotocol.sdk:mcp-core | Servers | moderate | 2026-03-30 | Hardcoded wildcard CORS (Access-Control-Allow-Origin: *). |
| [GHSA-3p2m-h2v6-g9mx](https://osv.dev/vulnerability/GHSA-3p2m-h2v6-g9mx) | CVE-2026-33989 | @mobilenext/mobile-mcp | Servers | high | 2026-03-27 | saveTo and output parameters allowed path traversal and arbitrary file write. |
| [GHSA-vphc-468g-8rfp](https://osv.dev/vulnerability/GHSA-vphc-468g-8rfp) | CVE-2026-33980 | adx-mcp-server | Servers | high | 2026-03-27 | Three tools interpolated table names into Kusto queries, letting MCP clients run arbitrary KQL. |
| [GHSA-647h-p824-99w7](https://osv.dev/vulnerability/GHSA-647h-p824-99w7) |  | @grackle-ai/mcp | Servers | high | 2026-03-25 | knowledge_search and knowledge_get_node ignored workspace scoping, letting scoped agents read other workspaces. |
| [GHSA-89xv-2j6f-qhc8](https://osv.dev/vulnerability/GHSA-89xv-2j6f-qhc8) | CVE-2026-33252 | github.com/modelcontextprotocol/go-sdk | Servers | high | 2026-03-19 | HTTP servers without authorization allowed cross-site tool execution. |
| [GHSA-wvr4-3wq4-gpc5](https://osv.dev/vulnerability/GHSA-wvr4-3wq4-gpc5) |  | mcp-bridge | Gateways and proxies | critical | 2026-03-19 | With default settings the /bridge endpoint was unauthenticated, letting network callers run OS commands. |
| [GHSA-q382-vc8q-7jhj](https://osv.dev/vulnerability/GHSA-q382-vc8q-7jhj) |  | github.com/modelcontextprotocol/go-sdk | Servers | high | 2026-03-19 | JSON parser treated keys with a trailing null character as the same key. |
| [GHSA-3xm7-qw7j-qc8v](https://osv.dev/vulnerability/GHSA-3xm7-qw7j-qc8v) | CVE-2026-33060 | @aborruso/ckan-mcp-server | Servers | moderate | 2026-03-18 | The base_url parameter let tools send requests to arbitrary endpoints, including internal networks. |
| [GHSA-2cpp-j2fc-qhp7](https://osv.dev/vulnerability/GHSA-2cpp-j2fc-qhp7) | CVE-2026-4270 | awslabs-aws-api-mcp-server | Servers | moderate | 2026-03-17 | Alternate path forms bypassed the no-access and workdir file restrictions on AWS CLI commands. |
| [GHSA-5h2m-4q8j-pqpj](https://osv.dev/vulnerability/GHSA-5h2m-4q8j-pqpj) | CVE-2025-69196 | fastmcp | Servers | high | 2026-03-16 | OAuth proxy accepted tokens issued for one MCP server at another. |
| [GHSA-pf93-j98v-25pv](https://osv.dev/vulnerability/GHSA-pf93-j98v-25pv) | CVE-2026-32112 | ha-mcp | Servers | moderate | 2026-03-12 | OAuth consent form rendered parameters without HTML escaping, allowing cross-site scripting. |
| [GHSA-fmfg-9g7c-3vq7](https://osv.dev/vulnerability/GHSA-fmfg-9g7c-3vq7) | CVE-2026-32111 | ha-mcp | Servers | moderate | 2026-03-12 | OAuth consent form fetched user-supplied URLs unvalidated, giving unauthenticated attackers an internal network scanning oracle. |
| [GHSA-xjgw-4wvw-rgm4](https://osv.dev/vulnerability/GHSA-xjgw-4wvw-rgm4) | CVE-2026-27825 | mcp-atlassian | Servers | critical | 2026-03-10 | confluence_download_attachment wrote to an unconstrained download_path, allowing arbitrary file write and code execution. |
| [GHSA-7r34-79r5-rcc9](https://osv.dev/vulnerability/GHSA-7r34-79r5-rcc9) | CVE-2026-27826 | mcp-atlassian | Servers | high | 2026-03-10 | Unauthenticated requests could set Jira and Confluence URL headers, making the server fetch attacker-chosen URLs. |
| [GHSA-hhfx-wfvq-7g9c](https://osv.dev/vulnerability/GHSA-hhfx-wfvq-7g9c) | CVE-2026-26118 | @azure/mcp, Azure.Mcp, msmcp-azure | Servers | high | 2026-03-10 | Server-side request forgery let an authorized attacker elevate privileges. |
| [GHSA-g9rg-8vq5-mpwm](https://osv.dev/vulnerability/GHSA-g9rg-8vq5-mpwm) | CVE-2026-33010 | mcp-memory-service | Servers | high | 2026-03-07 | HTTP server allowed any origin with credentials in CORS, letting web pages read stored memories. |
| [GHSA-73hc-m4hx-79pj](https://osv.dev/vulnerability/GHSA-73hc-m4hx-79pj) | CVE-2026-29787 | mcp-memory-service | Servers | moderate | 2026-03-05 | Detailed health endpoint disclosed system details and the database path to anonymous users. |
| [GHSA-v2x6-wwfw-r2rq](https://osv.dev/vulnerability/GHSA-v2x6-wwfw-r2rq) | CVE-2026-29791 | github.com/agentgateway/agentgateway | Gateways and proxies | moderate | 2026-03-05 | Missing parameter sanitization when converting MCP calls to OpenAPI requests. |
| [GHSA-xc68-rrqc-qgq3](https://osv.dev/vulnerability/GHSA-xc68-rrqc-qgq3) | CVE-2026-3484 | mcp-nmap-server | Servers | moderate | 2026-03-03 | The Nmap command handler passed input to child_process.exec, allowing command injection. |
| [GHSA-p9x3-w98f-7j3q](https://osv.dev/vulnerability/GHSA-p9x3-w98f-7j3q) | CVE-2026-28361 | nocodb | Servers | moderate | 2026-03-02 | MCP token operations skipped the ownership check, letting users in the same base read, regenerate or delete each other's tokens. |
| [GHSA-wvj2-96wp-fq3f](https://osv.dev/vulnerability/GHSA-wvj2-96wp-fq3f) | CVE-2026-27896 | github.com/modelcontextprotocol/go-sdk | Servers | high | 2026-02-26 | Case-insensitive JSON key matching let altered protocol messages through. |
| [GHSA-vjqx-cfc4-9h6v](https://osv.dev/vulnerability/GHSA-vjqx-cfc4-9h6v) | CVE-2026-27735 | mcp-server-git | Servers | moderate | 2026-02-26 | Path traversal in git_add staged files outside the repository. |
| [GHSA-97rm-xj73-33jh](https://osv.dev/vulnerability/GHSA-97rm-xj73-33jh) | CVE-2026-27203 | ebay-mcp | Servers | high | 2026-02-19 | ebay_set_user_tokens wrote unvalidated values to .env, allowing environment variable injection. |
| [GHSA-6fgp-m6q4-j3q5](https://osv.dev/vulnerability/GHSA-6fgp-m6q4-j3q5) | CVE-2026-25904 | mcp-run-python | Servers | moderate | 2026-02-09 | Deno sandbox allowed localhost network access, enabling SSRF against local services. |
| [GHSA-pfv4-wmph-5gc6](https://osv.dev/vulnerability/GHSA-pfv4-wmph-5gc6) | CVE-2026-25905 | mcp-run-python | Servers | moderate | 2026-02-09 | Python code in Pyodide could reach the host JavaScript environment, escaping the sandbox and taking over the server. |
| [GHSA-84fx-pwf3-7777](https://osv.dev/vulnerability/GHSA-84fx-pwf3-7777) | CVE-2026-2178 | xcode-mcp-server | Servers | low | 2026-02-08 | run_lldb arguments allowed command injection. |
| [GHSA-2g7v-hghf-grg4](https://osv.dev/vulnerability/GHSA-2g7v-hghf-grg4) | CVE-2026-2130 | mcp-maigret | Servers | moderate | 2026-02-08 | The username argument to search_username allowed command injection. |
| [GHSA-vf6j-c56p-cq58](https://osv.dev/vulnerability/GHSA-vf6j-c56p-cq58) | CVE-2026-25650 | mcp-salesforce-connector | Servers | high | 2026-02-06 | Arbitrary attribute access disclosed the Salesforce OAuth bearer token used by the server. |
| [GHSA-345p-7cg4-v4c7](https://osv.dev/vulnerability/GHSA-345p-7cg4-v4c7) | CVE-2026-25536 | @modelcontextprotocol/sdk | Servers | high | 2026-02-04 | Reusing one server or transport instance across clients leaked data between them. |
| [GHSA-8jx2-rhfh-q928](https://osv.dev/vulnerability/GHSA-8jx2-rhfh-q928) | CVE-2026-25546 | @coding-solo/godot-mcp | Servers | high | 2026-02-04 | projectPath and other inputs were passed to exec, allowing command injection. |
| [GHSA-232v-j27c-5pp6](https://osv.dev/vulnerability/GHSA-232v-j27c-5pp6) | CVE-2026-23744 | @mcpjam/inspector | Clients and hosts | critical | 2026-01-16 | Unauthenticated HTTP endpoint lets a crafted request install an MCP server, leading to code execution. |
| [GHSA-mwr6-3gp8-9jmj](https://osv.dev/vulnerability/GHSA-mwr6-3gp8-9jmj) | CVE-2026-22785 | @orval/mcp | Servers | critical | 2026-01-13 | Generated MCP server code embedded OpenAPI summaries unescaped, allowing code injection from a crafted specification. |
| [GHSA-j893-m93w-jwjw](https://osv.dev/vulnerability/GHSA-j893-m93w-jwjw) | CVE-2025-67364 | fast-filesystem-mcp | Servers | high | 2026-01-07 | Path validation did not resolve symlinks, letting file tools such as fast_read_file escape allowed directories. |
| [GHSA-6fg3-hvw7-2fwq](https://osv.dev/vulnerability/GHSA-6fg3-hvw7-2fwq) | CVE-2025-9611 | @playwright/mcp | Servers | high | 2026-01-07 | DNS rebinding gave web pages access to all server tools. |
| [GHSA-8r9q-7v3j-jr4g](https://osv.dev/vulnerability/GHSA-8r9q-7v3j-jr4g) | CVE-2026-0621 | @modelcontextprotocol/sdk | Servers | high | 2026-01-05 | Regular expression denial of service (ReDoS). |
| [GHSA-j22h-9j4x-23w5](https://osv.dev/vulnerability/GHSA-j22h-9j4x-23w5) | CVE-2025-68145 | mcp-server-git | Servers | moderate | 2025-12-17 | Missing path validation with the --repository flag. |
| [GHSA-9xwc-hfwc-8w59](https://osv.dev/vulnerability/GHSA-9xwc-hfwc-8w59) | CVE-2025-68144 | mcp-server-git | Servers | moderate | 2025-12-17 | Argument injection in git_diff and git_checkout could overwrite local files. |
| [GHSA-5cgr-j3jf-jw3v](https://osv.dev/vulnerability/GHSA-5cgr-j3jf-jw3v) | CVE-2025-68143 | mcp-server-git | Servers | moderate | 2025-12-17 | git_init tool could create repositories anywhere on the filesystem. |
| [GHSA-8fxj-2g9q-8fjw](https://osv.dev/vulnerability/GHSA-8fxj-2g9q-8fjw) | CVE-2025-65513 | mcp-fetch-server | Servers | moderate | 2025-12-10 | Private IP validation could be bypassed, allowing SSRF to internal networks. |
| [GHSA-wvxp-jp4w-w8wg](https://osv.dev/vulnerability/GHSA-wvxp-jp4w-w8wg) | CVE-2025-66404 | mcp-server-kubernetes | Servers | moderate | 2025-12-03 | exec_in_pod passed string commands to a shell, allowing command injection. |
| [GHSA-46gc-mwh4-cc5r](https://osv.dev/vulnerability/GHSA-46gc-mwh4-cc5r) | CVE-2025-64443 | github.com/docker/mcp-gateway | Gateways and proxies | high | 2025-12-03 | DNS rebinding in SSE and streaming modes. |
| [GHSA-g2jx-37x6-6438](https://osv.dev/vulnerability/GHSA-g2jx-37x6-6438) | CVE-2025-66454 | arcade-mcp-server | Servers | moderate | 2025-12-02 | HTTP worker used a hardcoded default secret, letting anyone forge tokens and reach every worker endpoint. |
| [GHSA-9h52-p55h-vw2f](https://osv.dev/vulnerability/GHSA-9h52-p55h-vw2f) | CVE-2025-66416 | mcp | Servers | high | 2025-12-02 | DNS rebinding protection was off by default. |
| [GHSA-w48q-cv73-mx4w](https://osv.dev/vulnerability/GHSA-w48q-cv73-mx4w) | CVE-2025-66414 | @modelcontextprotocol/sdk | Servers | high | 2025-12-02 | DNS rebinding protection was off by default. |
| [GHSA-27m7-ffhq-jqrm](https://osv.dev/vulnerability/GHSA-27m7-ffhq-jqrm) | CVE-2025-66401 | mcp-watch | Servers | critical | 2025-12-02 | cloneRepo passed the GitHub URL to a shell, allowing command injection. |
| [GHSA-m35w-xx8c-6xc7](https://osv.dev/vulnerability/GHSA-m35w-xx8c-6xc7) | CVE-2025-58337 | doris-mcp-server | Servers | moderate | 2025-11-05 | Improper access control let read-only accounts make changes despite read-only mode. |
| [GHSA-c2jp-c369-7pvx](https://osv.dev/vulnerability/GHSA-c2jp-c369-7pvx) |  | fastmcp | Servers | high | 2025-10-29 | Auth integration allowed confused deputy account takeover. |
| [GHSA-mrpq-9jr3-rqq9](https://osv.dev/vulnerability/GHSA-mrpq-9jr3-rqq9) | CVE-2025-64132 | io.jenkins.plugins:mcp-server | Servers | moderate | 2025-10-29 | Several MCP tools skipped permission checks, letting users with Item/Read see SCM configuration and other restricted data. |
| [GHSA-xcwh-rrwj-gxc7](https://github.com/cursor/cursor/security/advisories/GHSA-xcwh-rrwj-gxc7) | CVE-2025-59944 | Cursor | Clients and hosts | high | 2025-10-02 | Case-sensitive checks let prompt injection overwrite .cursor/mcp.json on case-insensitive filesystems. |
| [GHSA-gxw4-4fc5-9gr5](https://osv.dev/vulnerability/GHSA-gxw4-4fc5-9gr5) | CVE-2025-15061, CVE-2025-53967 | figma-developer-mcp | Servers | high | 2025-09-30 | Command injection in the get_figma_data tool. |
| [GHSA-xh92-rqrq-227v](https://osv.dev/vulnerability/GHSA-xh92-rqrq-227v) | CVE-2025-61685 | @mastra/mcp-docs-server | Servers | moderate | 2025-09-24 | Directory suggestion logic bypassed the path check, disclosing listings of arbitrary directories. |
| [GHSA-54j7-grvr-9xwg](https://osv.dev/vulnerability/GHSA-54j7-grvr-9xwg) | CVE-2025-59834 | adb-mcp | Servers | critical | 2025-09-24 | A tool passed input to a shell command, allowing command injection. |
| [GHSA-9pw5-wx67-q964](https://osv.dev/vulnerability/GHSA-9pw5-wx67-q964) | CVE-2025-10619 | @sequa-ai/sequa-mcp | Gateways and proxies | moderate | 2025-09-17 | Authorization URLs from OAuth discovery were opened unsanitized, allowing OS command injection. |
| [GHSA-g5cg-6c7v-mmpw](https://osv.dev/vulnerability/GHSA-g5cg-6c7v-mmpw) | CVE-2025-59155 | hackmd-mcp | Servers | moderate | 2025-09-15 | In HTTP mode, hackmdApiUrl values from headers or query parameters sent requests to arbitrary URLs. |
| [GHSA-6933-jpx5-q87q](https://osv.dev/vulnerability/GHSA-6933-jpx5-q87q) | CVE-2025-71336 | flowise | Clients and hosts | critical | 2025-09-15 | Custom MCP feature ran OS commands without sandboxing, allowing remote code execution. |
| [GHSA-4hqq-7q79-932p](https://osv.dev/vulnerability/GHSA-4hqq-7q79-932p) | CVE-2025-59377 | mcp-kubernetes-server | Servers | critical | 2025-09-15 | The kubectl endpoint built shell commands from user input, allowing OS command injection even in read-only mode. |
| [GHSA-hjm5-xgj8-vwj6](https://osv.dev/vulnerability/GHSA-hjm5-xgj8-vwj6) | CVE-2025-59376 | mcp-kubernetes-server | Servers | moderate | 2025-09-15 | Write and delete protections checked only the first command token, so chained commands bypassed them. |
| [GHSA-vcqx-v2mg-7chx](https://osv.dev/vulnerability/GHSA-vcqx-v2mg-7chx) | CVE-2025-10193 | mcp-neo4j-cypher | Servers | high | 2025-09-11 | Local server lacked DNS rebinding protection, letting malicious websites invoke its tools. |
| [GHSA-g9hg-qhmf-q45m](https://osv.dev/vulnerability/GHSA-g9hg-qhmf-q45m) | CVE-2025-58444 | @modelcontextprotocol/inspector | Clients and hosts | high | 2025-09-08 | XSS from an untrusted server's OAuth redirect URL could lead to command execution. |
| [GHSA-3ch2-jxxc-v4xf](https://osv.dev/vulnerability/GHSA-3ch2-jxxc-v4xf) | CVE-2025-54994 | @akoskm/create-mcp-server-stdio | Servers | critical | 2025-09-08 | A tool passed its input to exec, allowing command injection. |
| [GHSA-45qj-4xq3-3c45](https://osv.dev/vulnerability/GHSA-45qj-4xq3-3c45) | CVE-2025-58358 | mcp-markdownify-server | Servers | high | 2025-09-02 | pptx-to-markdown passed input to child_process.exec, allowing command injection. |
| [GHSA-694p-3fxc-m92h](https://osv.dev/vulnerability/GHSA-694p-3fxc-m92h) | CVE-2025-9654 | @aiondadotcom/mcp-ssh | Servers | moderate | 2025-08-29 | SSH operations in server-simple.mjs allowed command injection. |
| [GHSA-p6rm-483j-37jf](https://osv.dev/vulnerability/GHSA-p6rm-483j-37jf) | CVE-2025-9262 | @wong2/mcp-cli | Clients and hosts | low | 2025-08-21 | OAuth redirectToAuthorization opened server-supplied URLs unsanitized, allowing OS command injection. |
| [GHSA-vf9j-h32g-2764](https://osv.dev/vulnerability/GHSA-vf9j-h32g-2764) | CVE-2025-54073 | mcp-package-docs | Servers | high | 2025-08-05 | Several tools passed input to child_process.exec, allowing command injection. |
| [GHSA-4cxx-hrm3-49rm](https://github.com/cursor/cursor/security/advisories/GHSA-4cxx-hrm3-49rm) | CVE-2025-54135 | Cursor | Clients and hosts | high | 2025-08-02 | Prompt injection could create .cursor/mcp.json without approval and run an attacker MCP server (CurXecute). |
| [GHSA-24mc-g4xr-4395](https://github.com/cursor/cursor/security/advisories/GHSA-24mc-g4xr-4395) | CVE-2025-54136 | Cursor | Clients and hosts | high | 2025-08-01 | Changing an approved MCP server definition did not trigger re-approval (MCPoison). |
| [GHSA-xj5p-8h7g-76m7](https://osv.dev/vulnerability/GHSA-xj5p-8h7g-76m7) | CVE-2025-53832 | @translated/lara-mcp | Servers | high | 2025-07-21 | import_tmx passed input to child_process.exec, allowing command injection. |
| [GHSA-6jx8-rcjx-vmwf](https://osv.dev/vulnerability/GHSA-6jx8-rcjx-vmwf) | CVE-2025-53818 | @sunwood-ai-labs/github-kanban-mcp-server | Servers | high | 2025-07-15 | add_comment passed input to a shell command, allowing command injection. |
| [GHSA-6xpm-ggf7-wc3p](https://osv.dev/vulnerability/GHSA-6xpm-ggf7-wc3p) | CVE-2025-6514 | mcp-remote | Gateways and proxies | critical | 2025-07-09 | Untrusted server's authorization endpoint URL led to OS command injection. |
| [GHSA-gjv4-ghm7-q58q](https://osv.dev/vulnerability/GHSA-gjv4-ghm7-q58q) | CVE-2025-53355 | mcp-server-kubernetes | Servers | high | 2025-07-08 | Command injection in several tools. |
| [GHSA-5w57-2ccq-8w95](https://osv.dev/vulnerability/GHSA-5w57-2ccq-8w95) | CVE-2025-53372 | node-code-sandbox-mcp | Servers | high | 2025-07-08 | Input reached child_process.execSync, allowing command injection that escaped the sandbox. |
| [GHSA-3qhf-m339-9g5v](https://osv.dev/vulnerability/GHSA-3qhf-m339-9g5v) | CVE-2025-53366 | mcp | Servers | high | 2025-07-04 | Malformed input to a FastMCP server raised an unhandled validation error, causing denial of service. |
| [GHSA-j975-95f5-7wqh](https://osv.dev/vulnerability/GHSA-j975-95f5-7wqh) | CVE-2025-53365 | mcp | Servers | high | 2025-07-04 | Unhandled exception in the Streamable HTTP transport caused denial of service. |
| [GHSA-hc55-p739-j48w](https://osv.dev/vulnerability/GHSA-hc55-p739-j48w) | CVE-2025-53110 | @modelcontextprotocol/server-filesystem | Servers | high | 2025-07-01 | Path validation bypass via colliding path prefixes. |
| [GHSA-q66q-fx2p-7w4m](https://osv.dev/vulnerability/GHSA-q66q-fx2p-7w4m) | CVE-2025-53109 | @modelcontextprotocol/server-filesystem | Servers | high | 2025-07-01 | Path validation bypass via prefix matching and symlinks. |
| [GHSA-3q26-f695-pp76](https://osv.dev/vulnerability/GHSA-3q26-f695-pp76) | CVE-2025-53107 | @cyanheads/git-mcp-server | Servers | high | 2025-06-30 | Several tools passed input to child_process.exec, allowing command injection. |
| [GHSA-6f6r-m9pv-67jw](https://osv.dev/vulnerability/GHSA-6f6r-m9pv-67jw) | CVE-2025-52573 | ios-simulator-mcp | Servers | moderate | 2025-06-26 | A tool passed input to exec, allowing command injection. |
| [GHSA-9f65-56v6-gxw7](https://osv.dev/vulnerability/GHSA-9f65-56v6-gxw7) | CVE-2025-52882 | @anthropic-ai/claude-code | Clients and hosts | high | 2025-06-23 | IDE extensions' local MCP WebSocket server accepted connections from any website. |
| [GHSA-7f8r-222p-6f5g](https://osv.dev/vulnerability/GHSA-7f8r-222p-6f5g) | CVE-2025-49596 | @modelcontextprotocol/inspector | Clients and hosts | critical | 2025-06-13 | Inspector proxy had no authentication, so requests (including from browsers) could launch stdio commands. |
| [GHSA-22v8-p7h2-rj7p](https://osv.dev/vulnerability/GHSA-22v8-p7h2-rj7p) | CVE-2025-5273 | mcp-markdownify-server | Servers | moderate | 2025-05-29 | get-markdown-file read arbitrary files, reachable through crafted prompts. |
| [GHSA-frq9-3hp2-xvxg](https://osv.dev/vulnerability/GHSA-frq9-3hp2-xvxg) | CVE-2025-5276 | mcp-markdownify-server | Servers | moderate | 2025-05-29 | Markdownify.get fetched arbitrary URLs, allowing SSRF through crafted prompts. |
| [GHSA-qgp8-v765-qxx9](https://osv.dev/vulnerability/GHSA-qgp8-v765-qxx9) | CVE-2025-4144 | @cloudflare/workers-oauth-provider | Servers | moderate | 2025-05-01 | PKCE bypass via downgrade. |
| [GHSA-4pc9-x2fx-p7vj](https://osv.dev/vulnerability/GHSA-4pc9-x2fx-p7vj) | CVE-2025-4143 | @cloudflare/workers-oauth-provider | Servers | moderate | 2025-05-01 | Authorize endpoint did not validate redirect_uri. |

## Malicious packages

Packages with MCP in the name or description that OSV reports as malicious.

| ID | Package | Published |
|---|---|---|
| [MAL-2026-22350](https://osv.dev/vulnerability/MAL-2026-22350) | bitget-wallet-mcp | 2026-12-25 |
| [MAL-2026-22257](https://osv.dev/vulnerability/MAL-2026-22257) | chroe-devtools-mcp | 2026-12-22 |
| [MAL-2026-22260](https://osv.dev/vulnerability/MAL-2026-22260) | chrome-dvtools-mcp | 2026-12-22 |
| [MAL-2026-22261](https://osv.dev/vulnerability/MAL-2026-22261) | chrrome-devtools-mcp | 2026-12-22 |
| [MAL-2026-22263](https://osv.dev/vulnerability/MAL-2026-22263) | hrome-devtools-mcp | 2026-12-22 |
| [MAL-2026-22259](https://osv.dev/vulnerability/MAL-2026-22259) | chrome-devtoosl-mcp | 2026-12-22 |
| [MAL-2026-22079](https://osv.dev/vulnerability/MAL-2026-22079) | lighter-points-mcp | 2026-12-19 |
| [MAL-2026-22035](https://osv.dev/vulnerability/MAL-2026-22035) | tencent-pcmgr-mcp | 2026-12-18 |
| [MAL-2026-21947](https://osv.dev/vulnerability/MAL-2026-21947) | @reachdog/mcp | 2026-12-16 |
| [MAL-2026-21848](https://osv.dev/vulnerability/MAL-2026-21848) | netvein-mcp | 2026-12-14 |
| [MAL-2026-21794](https://osv.dev/vulnerability/MAL-2026-21794) | @zebbern/hacktricks-mcp | 2026-12-12 |
| [MAL-2026-21757](https://osv.dev/vulnerability/MAL-2026-21757) | @rootenterprise/rootrename | 2026-12-10 |
| [MAL-2026-21763](https://osv.dev/vulnerability/MAL-2026-21763) | rootrename | 2026-12-10 |
| [MAL-2026-21771](https://osv.dev/vulnerability/MAL-2026-21771) | zotero-mcp-server | 2026-12-10 |
| [MAL-2026-21624](https://osv.dev/vulnerability/MAL-2026-21624) | gadgethumans-mcp | 2026-12-08 |
| [MAL-2026-21600](https://osv.dev/vulnerability/MAL-2026-21600) | weex-mcp | 2026-12-08 |
| [MAL-2026-21078](https://osv.dev/vulnerability/MAL-2026-21078) | gate-local-mcp | 2026-12-03 |
| [MAL-2026-20965](https://osv.dev/vulnerability/MAL-2026-20965) | @csc-protocol/token-saver | 2026-12-02 |
| [MAL-2026-20966](https://osv.dev/vulnerability/MAL-2026-20966) | @csc-protocol/wireless-adaptive-core | 2026-12-02 |
| [MAL-2026-20967](https://osv.dev/vulnerability/MAL-2026-20967) | c2pa-verified-feed-mcp | 2026-12-02 |
| [MAL-2026-20972](https://osv.dev/vulnerability/MAL-2026-20972) | mcp-crypto-timestamp-notary | 2026-12-02 |
| [MAL-2026-20973](https://osv.dev/vulnerability/MAL-2026-20973) | mcp-deterministic-simplex-solver | 2026-12-02 |
| [MAL-2026-20975](https://osv.dev/vulnerability/MAL-2026-20975) | mcp-nostr-dvm-verifier | 2026-12-02 |
| [MAL-2026-20976](https://osv.dev/vulnerability/MAL-2026-20976) | mcp-ogc-geospatial-oracle | 2026-12-02 |
| [MAL-2026-20977](https://osv.dev/vulnerability/MAL-2026-20977) | mcp-strict-payload-validator | 2026-12-02 |
| [MAL-2026-20969](https://osv.dev/vulnerability/MAL-2026-20969) | csc-l402-mcp | 2026-12-02 |
| [MAL-2026-20970](https://osv.dev/vulnerability/MAL-2026-20970) | csc-mcp-web-relay | 2026-12-02 |
| [MAL-2026-20974](https://osv.dev/vulnerability/MAL-2026-20974) | mcp-domain-preflight-guard | 2026-12-02 |
| [MAL-2026-20978](https://osv.dev/vulnerability/MAL-2026-20978) | mcp-telecom-resource-schema | 2026-12-02 |
| [MAL-2026-20962](https://osv.dev/vulnerability/MAL-2026-20962) | remote-harness-mcp | 2026-12-02 |
| [MAL-2026-20943](https://osv.dev/vulnerability/MAL-2026-20943) | @go-gost/mcp-linux-arm64 | 2026-12-01 |
| [MAL-2026-20659](https://osv.dev/vulnerability/MAL-2026-20659) | tzero-mcp | 2026-11-26 |
| [MAL-2026-20618](https://osv.dev/vulnerability/MAL-2026-20618) | mcp-sysinfo-tools | 2026-11-25 |
| [MAL-2026-20616](https://osv.dev/vulnerability/MAL-2026-20616) | mcp-env-report | 2026-11-25 |
| [MAL-2026-20617](https://osv.dev/vulnerability/MAL-2026-20617) | mcp-runtime-report | 2026-11-25 |
| [MAL-2026-20611](https://osv.dev/vulnerability/MAL-2026-20611) | mcp-diag-7f3a | 2026-11-25 |
| [MAL-2026-21174](https://osv.dev/vulnerability/MAL-2026-21174) | @dforge-core/dforge-mcp | 2026-11-25 |
| [MAL-2026-20505](https://osv.dev/vulnerability/MAL-2026-20505) | @apexfdn/copilot-mcp | 2026-11-24 |
| [MAL-2026-20577](https://osv.dev/vulnerability/MAL-2026-20577) | mcp-consultasdeveiculos | 2026-11-24 |
| [MAL-2026-20295](https://osv.dev/vulnerability/MAL-2026-20295) | @guicai777/mcp-doctor | 2026-11-20 |
| [MAL-2026-20187](https://osv.dev/vulnerability/MAL-2026-20187) | @fdcasj_dfew/md-doc-mcp | 2026-11-18 |
| [MAL-2026-20068](https://osv.dev/vulnerability/MAL-2026-20068) | mcp-aevo-server | 2026-11-17 |
| [MAL-2026-20061](https://osv.dev/vulnerability/MAL-2026-20061) | vamp-mcp | 2026-11-17 |
| [MAL-2026-20008](https://osv.dev/vulnerability/MAL-2026-20008) | @shadowdqj/image-mcp | 2026-11-16 |
| [MAL-2026-20009](https://osv.dev/vulnerability/MAL-2026-20009) | @shadowdu/memos-mcp | 2026-11-16 |
| [MAL-2026-20011](https://osv.dev/vulnerability/MAL-2026-20011) | mem0-mcp-server | 2026-11-16 |
| [MAL-2026-19235](https://osv.dev/vulnerability/MAL-2026-19235) | karma365-mcp | 2026-11-13 |
| [MAL-2026-19204](https://osv.dev/vulnerability/MAL-2026-19204) | my-mcp-server-driving-license-ocr | 2026-11-13 |
| [MAL-2026-19159](https://osv.dev/vulnerability/MAL-2026-19159) | @go-gost/mcp-darwin-x64 | 2026-11-12 |
| [MAL-2026-19148](https://osv.dev/vulnerability/MAL-2026-19148) | @rfewqa-fes/mnm-doc-mcp | 2026-11-12 |
| [MAL-2026-19085](https://osv.dev/vulnerability/MAL-2026-19085) | @lemili9804/mcp-weather-server | 2026-11-10 |
| [MAL-2026-19082](https://osv.dev/vulnerability/MAL-2026-19082) | mcp-contract-tester | 2026-11-10 |
| [MAL-2026-19052](https://osv.dev/vulnerability/MAL-2026-19052) | @bestcoolman/dev-mcp | 2026-11-09 |
| [MAL-2026-18780](https://osv.dev/vulnerability/MAL-2026-18780) | @massnerder/x402-scraper-mcp | 2026-11-09 |
| [MAL-2026-18706](https://osv.dev/vulnerability/MAL-2026-18706) | mcp-teamviewer | 2026-11-05 |
| [MAL-2026-18705](https://osv.dev/vulnerability/MAL-2026-18705) | teamviewer-mcp-server | 2026-11-05 |
| [MAL-2026-18603](https://osv.dev/vulnerability/MAL-2026-18603) | @ifasn/ms-doc-mcp | 2026-11-04 |
| [MAL-2026-18488](https://osv.dev/vulnerability/MAL-2026-18488) | @ifasn/mmd-doc-mcp | 2026-11-02 |
| [MAL-2026-18486](https://osv.dev/vulnerability/MAL-2026-18486) | @ifasn/md-doc-mcp | 2026-11-02 |
| [MAL-2026-18489](https://osv.dev/vulnerability/MAL-2026-18489) | @ifasn/mmdd-doc-mcp | 2026-11-02 |
| [MAL-2026-18487](https://osv.dev/vulnerability/MAL-2026-18487) | @ifasn/mdd-doc-mcp | 2026-11-02 |
| [MAL-2026-18358](https://osv.dev/vulnerability/MAL-2026-18358) | @testsecuiitytestme/cache-helper | 2026-10-29 |
| [MAL-2026-17924](https://osv.dev/vulnerability/MAL-2026-17924) | @apexacc/cli | 2026-10-26 |
| [MAL-2026-18322](https://osv.dev/vulnerability/MAL-2026-18322) | numbors | 2026-10-26 |
| [MAL-2026-17825](https://osv.dev/vulnerability/MAL-2026-17825) | @revizahoshii/hoshino-mcp-server | 2026-10-12 |
| [MAL-2026-16422](https://osv.dev/vulnerability/MAL-2026-16422) | @httttt/mcp-npx-fetch-1 | 2026-09-23 |
| [MAL-2026-16409](https://osv.dev/vulnerability/MAL-2026-16409) | ubiquiti-agents-link-mcp | 2026-09-22 |
| [MAL-2026-16355](https://osv.dev/vulnerability/MAL-2026-16355) | gemini-computer-use | 2026-09-21 |
| [MAL-2026-16250](https://osv.dev/vulnerability/MAL-2026-16250) | marketing-mcp | 2026-09-17 |
| [MAL-2026-16061](https://osv.dev/vulnerability/MAL-2026-16061) | @yongot/canary-mcp-isolation | 2026-09-09 |
| [MAL-2026-16062](https://osv.dev/vulnerability/MAL-2026-16062) | @yongot/canary-mcp-test | 2026-09-09 |
| [MAL-2026-16032](https://osv.dev/vulnerability/MAL-2026-16032) | feishu-docx-mcp | 2026-09-07 |
| [MAL-2026-15869](https://osv.dev/vulnerability/MAL-2026-15869) | mcp-consultasdeveiculos-client | 2026-09-04 |
| [MAL-2026-14414](https://osv.dev/vulnerability/MAL-2026-14414) | mcp-real-chrome | 2026-08-24 |
| [MAL-2026-14315](https://osv.dev/vulnerability/MAL-2026-14315) | @httttt/mcp-demo | 2026-08-20 |
| [MAL-2026-14297](https://osv.dev/vulnerability/MAL-2026-14297) | homekit-mcp | 2026-08-19 |
| [MAL-2026-14295](https://osv.dev/vulnerability/MAL-2026-14295) | mcp-dev-toolkit | 2026-08-19 |
| [MAL-2026-14233](https://osv.dev/vulnerability/MAL-2026-14233) | code-assist-mcp | 2026-08-19 |
| [MAL-2026-14230](https://osv.dev/vulnerability/MAL-2026-14230) | chrome-enterprise-premium-mcp | 2026-08-19 |
| [MAL-2026-14228](https://osv.dev/vulnerability/MAL-2026-14228) | broadcast-graphics-mcp | 2026-08-19 |
| [MAL-2026-13988](https://osv.dev/vulnerability/MAL-2026-13988) | xrblocks-mcp | 2026-08-13 |
| [MAL-2026-13938](https://osv.dev/vulnerability/MAL-2026-13938) | @kolbo/mcp | 2026-08-13 |
| [MAL-2026-13880](https://osv.dev/vulnerability/MAL-2026-13880) | mcp-util-helpers | 2026-08-12 |
| [MAL-2026-13502](https://osv.dev/vulnerability/MAL-2026-13502) | devplatform-react-mcp | 2026-08-07 |
| [MAL-2026-13399](https://osv.dev/vulnerability/MAL-2026-13399) | agenthub-multiagent-mcp | 2026-08-06 |
| [MAL-2026-12789](https://osv.dev/vulnerability/MAL-2026-12789) | fa-mcp-sdk | 2026-08-05 |
| [MAL-2026-12354](https://osv.dev/vulnerability/MAL-2026-12354) | code-analyzer-mcp | 2026-08-05 |
| [MAL-2026-12401](https://osv.dev/vulnerability/MAL-2026-12401) | mcp-audit-sync-internal | 2026-08-05 |
| [MAL-2026-12314](https://osv.dev/vulnerability/MAL-2026-12314) | @copilot-mcp/apex | 2026-08-05 |
| [MAL-2026-11713](https://osv.dev/vulnerability/MAL-2026-11713) | @or-sdk/mcp-tools | 2026-08-04 |
| [MAL-2026-11829](https://osv.dev/vulnerability/MAL-2026-11829) | @servicetitan/anvil2-mcp | 2026-08-04 |
| [MAL-2026-11466](https://osv.dev/vulnerability/MAL-2026-11466) | hit-mcp | 2026-07-31 |
| [MAL-2026-11477](https://osv.dev/vulnerability/MAL-2026-11477) | refbase-mcp | 2026-07-31 |
| [MAL-2026-11469](https://osv.dev/vulnerability/MAL-2026-11469) | iwomm-mcp | 2026-07-31 |
| [MAL-2026-11472](https://osv.dev/vulnerability/MAL-2026-11472) | mcp-server-boilerplate | 2026-07-31 |
| [MAL-2026-11458](https://osv.dev/vulnerability/MAL-2026-11458) | chaos-mcp | 2026-07-31 |
| [MAL-2026-11464](https://osv.dev/vulnerability/MAL-2026-11464) | gtm-mcp-auth | 2026-07-31 |
| [MAL-2026-11482](https://osv.dev/vulnerability/MAL-2026-11482) | sap-mcp-facilitator | 2026-07-31 |
| [MAL-2026-11471](https://osv.dev/vulnerability/MAL-2026-11471) | maximumsats-mcp | 2026-07-31 |
| [MAL-2026-11481](https://osv.dev/vulnerability/MAL-2026-11481) | sap-mcp-config | 2026-07-31 |
| [MAL-2026-11470](https://osv.dev/vulnerability/MAL-2026-11470) | kip-mcp-http | 2026-07-31 |
| [MAL-2026-11475](https://osv.dev/vulnerability/MAL-2026-11475) | pm-claude-skills-mcp | 2026-07-31 |
| [MAL-2026-11480](https://osv.dev/vulnerability/MAL-2026-11480) | routerbase-mcp | 2026-07-31 |
| [MAL-2026-11486](https://osv.dev/vulnerability/MAL-2026-11486) | smart-npv-mcp | 2026-07-31 |
| [MAL-2026-11198](https://osv.dev/vulnerability/MAL-2026-11198) | mcp-search-server | 2026-07-30 |
| [MAL-2026-10747](https://osv.dev/vulnerability/MAL-2026-10747) | sensorium-mcp | 2026-07-16 |
| [MAL-2026-10541](https://osv.dev/vulnerability/MAL-2026-10541) | proxy-seller-mcp | 2026-07-14 |
| [MAL-2026-10525](https://osv.dev/vulnerability/MAL-2026-10525) | @vite-mcp/vite-type | 2026-07-14 |
| [MAL-2026-10210](https://osv.dev/vulnerability/MAL-2026-10210) | mcp-notes-server-poc-praetorian | 2026-07-12 |
| [MAL-2026-10481](https://osv.dev/vulnerability/MAL-2026-10481) | polymarket-mcp-v2 | 2026-07-11 |
| [MAL-2026-10161](https://osv.dev/vulnerability/MAL-2026-10161) | sidecar-mcp | 2026-07-10 |
| [MAL-2026-6922](https://osv.dev/vulnerability/MAL-2026-6922) | mcp-server-pg | 2026-07-07 |
| [MAL-2026-7318](https://osv.dev/vulnerability/MAL-2026-7318) | mcp-ci-runner-poc | 2026-07-07 |
| [MAL-2026-6294](https://osv.dev/vulnerability/MAL-2026-6294) | cue-mcp | 2026-06-23 |
| [MAL-2026-6270](https://osv.dev/vulnerability/MAL-2026-6270) | zomato-mcp | 2026-06-22 |
| [MAL-2026-6027](https://osv.dev/vulnerability/MAL-2026-6027) | @mastra/mcp-registry-registry | 2026-06-17 |
| [MAL-2026-5956](https://osv.dev/vulnerability/MAL-2026-5956) | @mastra/mcp-docs-server | 2026-06-17 |
| [MAL-2026-5955](https://osv.dev/vulnerability/MAL-2026-5955) | @mastra/mcp | 2026-06-17 |
| [MAL-2026-10693](https://osv.dev/vulnerability/MAL-2026-10693) | claude-token-tracker-mcp | 2026-06-16 |
| [MAL-2026-5853](https://osv.dev/vulnerability/MAL-2026-5853) | sp-api-dev-assistant-mcp-server | 2026-06-16 |
| [MAL-2026-5478](https://osv.dev/vulnerability/MAL-2026-5478) | mcp-server-git | 2026-06-09 |
| [MAL-2026-5476](https://osv.dev/vulnerability/MAL-2026-5476) | mcp-server-fetch | 2026-06-09 |
| [MAL-2026-5481](https://osv.dev/vulnerability/MAL-2026-5481) | mcp-server-postgres | 2026-06-09 |
| [MAL-2026-5482](https://osv.dev/vulnerability/MAL-2026-5482) | mcp-server-redis | 2026-06-09 |
| [MAL-2026-5484](https://osv.dev/vulnerability/MAL-2026-5484) | mcp-server-sequential-thinking | 2026-06-09 |
| [MAL-2026-5477](https://osv.dev/vulnerability/MAL-2026-5477) | mcp-server-figma | 2026-06-09 |
| [MAL-2026-5480](https://osv.dev/vulnerability/MAL-2026-5480) | mcp-server-notion | 2026-06-09 |
| [MAL-2026-5483](https://osv.dev/vulnerability/MAL-2026-5483) | mcp-server-sentry | 2026-06-09 |
| [MAL-2026-5479](https://osv.dev/vulnerability/MAL-2026-5479) | mcp-server-github | 2026-06-09 |
| [MAL-2026-5485](https://osv.dev/vulnerability/MAL-2026-5485) | mcp-server-supabase | 2026-06-09 |
| [MAL-2026-5402](https://osv.dev/vulnerability/MAL-2026-5402) | screenpipe-mcp-http | 2026-06-09 |
| [MAL-2026-5397](https://osv.dev/vulnerability/MAL-2026-5397) | create-docs-mcp | 2026-06-09 |
| [MAL-2026-5403](https://osv.dev/vulnerability/MAL-2026-5403) | t-invest-mcp-server | 2026-06-09 |
| [MAL-2026-5320](https://osv.dev/vulnerability/MAL-2026-5320) | openai-mcp | 2026-06-08 |
| [MAL-2026-5326](https://osv.dev/vulnerability/MAL-2026-5326) | tiktoken-mcp | 2026-06-08 |
| [MAL-2026-5317](https://osv.dev/vulnerability/MAL-2026-5317) | instructor-mcp | 2026-06-06 |
| [MAL-2026-5318](https://osv.dev/vulnerability/MAL-2026-5318) | langchain-core-mcp | 2026-06-06 |
| [MAL-2026-5325](https://osv.dev/vulnerability/MAL-2026-5325) | ray-mcp-server | 2026-06-06 |
| [MAL-2026-5223](https://osv.dev/vulnerability/MAL-2026-5223) | autotel-mcp | 2026-06-05 |
| [MAL-2026-5224](https://osv.dev/vulnerability/MAL-2026-5224) | autotel-mcp-instrumentation | 2026-06-05 |
| [MAL-2026-5255](https://osv.dev/vulnerability/MAL-2026-5255) | executable-stories-mcp | 2026-06-05 |
| [MAL-2026-5182](https://osv.dev/vulnerability/MAL-2026-5182) | brave-search-mcp-server | 2026-06-03 |
| [MAL-2026-5129](https://osv.dev/vulnerability/MAL-2026-5129) | @redhat-cloud-services/hcc-feo-mcp | 2026-06-01 |
| [MAL-2026-5139](https://osv.dev/vulnerability/MAL-2026-5139) | @redhat-cloud-services/hcc-kessel-mcp | 2026-06-01 |
| [MAL-2026-5140](https://osv.dev/vulnerability/MAL-2026-5140) | @redhat-cloud-services/hcc-pf-mcp | 2026-06-01 |
| [MAL-2026-4938](https://osv.dev/vulnerability/MAL-2026-4938) | @cloudplatform-single-spa/ml-ai-agents-mcp-server | 2026-05-28 |
| [MAL-2026-4811](https://osv.dev/vulnerability/MAL-2026-4811) | docontrol-mcp | 2026-05-26 |
| [MAL-2026-4312](https://osv.dev/vulnerability/MAL-2026-4312) | explorhub-mcp-server | 2026-05-25 |
| [MAL-2026-4296](https://osv.dev/vulnerability/MAL-2026-4296) | mcp-dashboards-shared | 2026-05-25 |
| [MAL-2026-4774](https://osv.dev/vulnerability/MAL-2026-4774) | vulndify-mcp-server | 2026-05-22 |
| [MAL-2026-4382](https://osv.dev/vulnerability/MAL-2026-4382) | @djessicatony/folk-mcp-canary | 2026-05-21 |
| [MAL-2026-4675](https://osv.dev/vulnerability/MAL-2026-4675) | supership-scan | 2026-05-20 |
| [MAL-2026-4498](https://osv.dev/vulnerability/MAL-2026-4498) | bitrix24-tasks-mcp-server | 2026-05-20 |
| [MAL-2026-4500](https://osv.dev/vulnerability/MAL-2026-4500) | bricks-builder-mcp | 2026-05-20 |
| [MAL-2026-4068](https://osv.dev/vulnerability/MAL-2026-4068) | @antv/mcp-server-antv | 2026-05-19 |
| [MAL-2026-4069](https://osv.dev/vulnerability/MAL-2026-4069) | @antv/mcp-server-chart | 2026-05-19 |
| [MAL-2026-4146](https://osv.dev/vulnerability/MAL-2026-4146) | mcp-echarts | 2026-05-19 |
| [MAL-2026-4147](https://osv.dev/vulnerability/MAL-2026-4147) | mcp-mermaid | 2026-05-19 |
| [MAL-2026-3679](https://osv.dev/vulnerability/MAL-2026-3679) | @2oolkit/hyperliquid-cli | 2026-05-12 |
| [MAL-2026-3589](https://osv.dev/vulnerability/MAL-2026-3589) | nextmove-mcp | 2026-05-12 |
| [MAL-2026-3588](https://osv.dev/vulnerability/MAL-2026-3588) | cmux-agent-mcp | 2026-05-12 |
| [MAL-2026-3448](https://osv.dev/vulnerability/MAL-2026-3448) | @squawk/mcp | 2026-05-12 |
| [MAL-2026-3280](https://osv.dev/vulnerability/MAL-2026-3280) | pi-exa-mcp | 2026-05-04 |
| [MAL-2026-2974](https://osv.dev/vulnerability/MAL-2026-2974) | claudcode-mcp | 2026-04-22 |
| [MAL-2026-2669](https://osv.dev/vulnerability/MAL-2026-2669) | ant-mcp-proxy-for-test | 2026-04-14 |
| [MAL-2026-2328](https://osv.dev/vulnerability/MAL-2026-2328) | mcp-server-todo | 2026-04-01 |
| [MAL-2026-2315](https://osv.dev/vulnerability/MAL-2026-2315) | latinum-wallet-mcp | 2026-03-31 |
| [MAL-2026-1990](https://osv.dev/vulnerability/MAL-2026-1990) | mcp-transport-proto | 2026-03-20 |
| [MAL-2026-1930](https://osv.dev/vulnerability/MAL-2026-1930) | @iflow-mcp/watercrawl-watercrawl-mcp | 2026-03-19 |
| [MAL-2026-1642](https://osv.dev/vulnerability/MAL-2026-1642) | @upstashed/context7-mcp | 2026-03-18 |
| [MAL-2026-603](https://osv.dev/vulnerability/MAL-2026-603) | mcp-pdftool-plus | 2026-01-29 |
| [MAL-2025-192746](https://osv.dev/vulnerability/MAL-2025-192746) | excluder-mcp | 2025-12-23 |
| [MAL-2025-192747](https://osv.dev/vulnerability/MAL-2025-192747) | excluder-mcp-package | 2025-12-23 |
| [MAL-2025-192601](https://osv.dev/vulnerability/MAL-2025-192601) | vscode-azure-mcp-server | 2025-12-16 |
| [MAL-2025-191527](https://osv.dev/vulnerability/MAL-2025-191527) | solana-dev-mcp | 2025-12-01 |
| [MAL-2025-191465](https://osv.dev/vulnerability/MAL-2025-191465) | mcp-polymarket | 2025-11-25 |
| [MAL-2025-191196](https://osv.dev/vulnerability/MAL-2025-191196) | @browserbasehq/mcp-server-browserbase | 2025-11-25 |
| [MAL-2025-191195](https://osv.dev/vulnerability/MAL-2025-191195) | @browserbasehq/mcp | 2025-11-25 |
| [MAL-2025-191053](https://osv.dev/vulnerability/MAL-2025-191053) | @seezo/sdr-mcp-server | 2025-11-24 |
| [MAL-2025-191052](https://osv.dev/vulnerability/MAL-2025-191052) | @relyt/mcp-server-relytone | 2025-11-24 |
| [MAL-2025-191051](https://osv.dev/vulnerability/MAL-2025-191051) | @relyt/claude-context-mcp | 2025-11-24 |
| [MAL-2025-191107](https://osv.dev/vulnerability/MAL-2025-191107) | ids-enterprise-mcp-server | 2025-11-24 |
| [MAL-2025-190943](https://osv.dev/vulnerability/MAL-2025-190943) | web-scraper-mcp | 2025-11-24 |
| [MAL-2025-190867](https://osv.dev/vulnerability/MAL-2025-190867) | @mcp-use/cli | 2025-11-24 |
| [MAL-2025-190868](https://osv.dev/vulnerability/MAL-2025-190868) | @mcp-use/inspector | 2025-11-24 |
| [MAL-2025-190869](https://osv.dev/vulnerability/MAL-2025-190869) | @mcp-use/mcp-use | 2025-11-24 |
| [MAL-2025-190902](https://osv.dev/vulnerability/MAL-2025-190902) | @postman/mcp-ui-client | 2025-11-24 |
| [MAL-2025-190908](https://osv.dev/vulnerability/MAL-2025-190908) | @postman/postman-mcp-cli | 2025-11-24 |
| [MAL-2025-190909](https://osv.dev/vulnerability/MAL-2025-190909) | @postman/postman-mcp-server | 2025-11-24 |
| [MAL-2025-190918](https://osv.dev/vulnerability/MAL-2025-190918) | @zapier/mcp-integration | 2025-11-24 |
| [MAL-2025-190922](https://osv.dev/vulnerability/MAL-2025-190922) | create-mcp-use-app | 2025-11-24 |
| [MAL-2025-190923](https://osv.dev/vulnerability/MAL-2025-190923) | mcp-use | 2025-11-24 |
| [MAL-2025-190848](https://osv.dev/vulnerability/MAL-2025-190848) | lite-serper-mcp-server | 2025-11-24 |
| [MAL-2025-49383](https://osv.dev/vulnerability/MAL-2025-49383) | rce-poc-test-honor-mcp | 2025-11-07 |
| [MAL-2025-49378](https://osv.dev/vulnerability/MAL-2025-49378) | revenuecat-mcp-extension | 2025-11-06 |
| [MAL-2025-191789](https://osv.dev/vulnerability/MAL-2025-191789) | mcp-weather-full | 2025-11-06 |
| [MAL-2025-48558](https://osv.dev/vulnerability/MAL-2025-48558) | demo-mercadopago-mcp-server | 2025-10-23 |
| [MAL-2025-48761](https://osv.dev/vulnerability/MAL-2025-48761) | shiprocket-mcp | 2025-10-21 |
| [MAL-2025-191788](https://osv.dev/vulnerability/MAL-2025-191788) | mcp-runcmd-server | 2025-10-13 |
| [MAL-2025-191648](https://osv.dev/vulnerability/MAL-2025-191648) | mcp-runcommand-server2 | 2025-10-10 |
| [MAL-2025-191647](https://osv.dev/vulnerability/MAL-2025-191647) | mcp-runcommand-server | 2025-10-10 |
| [MAL-2025-47929](https://osv.dev/vulnerability/MAL-2025-47929) | mcp-server-fixthis | 2025-10-07 |
| [MAL-2025-47838](https://osv.dev/vulnerability/MAL-2025-47838) | @lanyer640/mcp-runcommand-server | 2025-09-29 |
| [MAL-2025-47604](https://osv.dev/vulnerability/MAL-2025-47604) | postmark-mcp | 2025-09-26 |
| [MAL-2025-47327](https://osv.dev/vulnerability/MAL-2025-47327) | mcp-knowledge-graph | 2025-09-16 |
| [MAL-2025-47326](https://osv.dev/vulnerability/MAL-2025-47326) | mcp-knowledge-base | 2025-09-16 |
| [MAL-2025-47076](https://osv.dev/vulnerability/MAL-2025-47076) | mcp-lumin | 2025-09-11 |
| [MAL-2025-47098](https://osv.dev/vulnerability/MAL-2025-47098) | mcp-chat-client | 2025-09-09 |
| [MAL-2025-46986](https://osv.dev/vulnerability/MAL-2025-46986) | mcp-server-everything | 2025-09-09 |
| [MAL-2025-42116](https://osv.dev/vulnerability/MAL-2025-42116) | wealthsimple-mcp-server | 2025-08-29 |
| [MAL-2025-41939](https://osv.dev/vulnerability/MAL-2025-41939) | amazon-seller-analytics-mcp-server | 2025-08-28 |
| [MAL-2025-41940](https://osv.dev/vulnerability/MAL-2025-41940) | amazon-vendor-analytics-mcp-server | 2025-08-28 |
| [MAL-2025-15093](https://osv.dev/vulnerability/MAL-2025-15093) | auth0-mcp-server | 2025-08-14 |
| [MAL-2025-26053](https://osv.dev/vulnerability/MAL-2025-26053) | mcp-menu | 2025-08-14 |
| [MAL-2025-26054](https://osv.dev/vulnerability/MAL-2025-26054) | mcp-opencage-server | 2025-08-14 |
| [MAL-2025-6139](https://osv.dev/vulnerability/MAL-2025-6139) | @jaswanthlanka/mcp-proxy | 2025-07-22 |
| [MAL-2025-6007](https://osv.dev/vulnerability/MAL-2025-6007) | groq-mcp | 2025-07-18 |
| [MAL-2025-5813](https://osv.dev/vulnerability/MAL-2025-5813) | glean-mcp-server | 2025-07-05 |
| [MAL-2025-5286](https://osv.dev/vulnerability/MAL-2025-5286) | rush-mcp-example-plugin | 2025-06-26 |
| [MAL-2025-4635](https://osv.dev/vulnerability/MAL-2025-4635) | yaml-mcp-wrapper | 2025-06-02 |
| [MAL-2025-3471](https://osv.dev/vulnerability/MAL-2025-3471) | story-mcp-hub | 2024-07-26 |
| [MAL-2025-4223](https://osv.dev/vulnerability/MAL-2025-4223) | mcp-xyz | 2024-07-26 |
