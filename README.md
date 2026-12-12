# aws-mcp

[![CI](https://github.com/rangertaha/aws-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/rangertaha/aws-mcp/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/rangertaha/aws-mcp.svg)](https://pkg.go.dev/github.com/rangertaha/aws-mcp)

An [MCP](https://modelcontextprotocol.io) server written in Go for AWS, built on
[aws-sdk-go-v2](https://github.com/aws/aws-sdk-go-v2).

Instead of a hand-written tool for each AWS API call, it finds the operations on each
SDK service client by reflection and calls them generically. That covers 426 services
through a few tools. This is still a work in progress, tool names and config may change.

Docs: https://rangertaha.github.io/aws-mcp/

## Requirements

* AWS credentials from the standard chain (environment, `~/.aws`, SSO or an IAM role)
* [Go](https://go.dev/doc/install) to build from source

## Installation

Download a binary for Linux, macOS or Windows (amd64 or arm64) from the
[latest release](https://github.com/rangertaha/aws-mcp/releases/latest), or install it with Go

```sh
go install github.com/rangertaha/aws-mcp/cmd/aws@latest
```

Or build from source, the binary ends up in `./bin/aws`

```sh
git clone https://github.com/rangertaha/aws-mcp
cd aws-mcp
make build
```

The binary is named `aws`, the same as the AWS CLI, so watch which one comes first on your `PATH`.
It's also large (around 670MB) because the linker can't drop code for operations that are only
called by name at runtime. See [Architecture](https://rangertaha.github.io/aws-mcp/architecture/).

## Configuration

Credentials come from the AWS credential chain and aren't stored by the server.
These variables change how it runs

| Variable       | Required | Description |
| -------------- | :------: | ----------- |
| `AWS_REGION`   | no | Region |
| `AWS_TOOLSETS` | no | Comma-separated AWS service names to enable, or `all` (default) |
| `AWS_READONLY` | no | `true` to reject operations that change AWS state |

An unknown name in `AWS_TOOLSETS` stops the server at startup. See
[Services](https://rangertaha.github.io/aws-mcp/services/) for the names.

## Usage

Check your credentials (calls STS GetCallerIdentity)

```sh
aws test
```

Run the MCP server over stdio (this is also what a bare `aws` does)

```sh
aws mcp
```

Add it to Claude Code, with `--env AWS_PROFILE=...` if you don't use the default profile

```sh
claude mcp add aws -- aws mcp
```

See [Configuration](https://rangertaha.github.io/aws-mcp/configuration/) for the Claude Desktop config.

The repo also has a `.mcp.json` that runs the server with `go run`, so Claude Code
picks it up when opened in a checkout.

## Tools

* `aws_list_services` lists every service `aws_invoke` can reach
* `aws_list_operations` lists a service's operations and marks the ones that change state or can't be called
* `aws_describe_operation` returns an operation's input and output JSON Schema
* `aws_invoke` calls an operation by service and operation name with a JSON input
* `aws_list_profiles` lists profiles from the shared config and credentials files
* `aws_use_profile` switches the active profile
* `aws_whoami` checks credentials with STS GetCallerIdentity

There is one prompt, `survey_bucket`, which lists an S3 bucket and sums up its size and object count.

Operations with streaming bodies, document fields or union inputs can't go through
generic JSON dispatch (S3 object bodies and DynamoDB `AttributeValue` are the common ones).
`aws_list_operations` shows which ones.

## Documentation

[Install](https://rangertaha.github.io/aws-mcp/install/), [Configuration](https://rangertaha.github.io/aws-mcp/configuration/), [CLI](https://rangertaha.github.io/aws-mcp/cli/), [Services](https://rangertaha.github.io/aws-mcp/services/), [Prompts](https://rangertaha.github.io/aws-mcp/prompts/), [Architecture](https://rangertaha.github.io/aws-mcp/architecture/), [Development](https://rangertaha.github.io/aws-mcp/development/)

## License

[MIT](LICENSE)
