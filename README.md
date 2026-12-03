# dnstxtjwt

A Go library for creating and using JWTs via DNS TXT records.

[![Build Status](https://github.com/rdkcentral/dnstxtjwt/actions/workflows/ci.yml/badge.svg)](https://github.com/rdkcentral/dnstxtjwt/actions/workflows/ci.yml)
[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/dnstxtjwt/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/release/rdkcentral/dnstxtjwt.svg)](https://github.com/rdkcentral/dnstxtjwt/releases)
[![GoDoc](https://pkg.go.dev/badge/github.com/rdkcentral/dnstxtjwt)](https://pkg.go.dev/github.com/rdkcentral/dnstxtjwt)

> [!NOTE]
> This repository moved from [xmidt-org/dnstxtjwt](https://github.com/xmidt-org/dnstxtjwt).
> The Go module path is now `github.com/rdkcentral/dnstxtjwt`. To migrate, change
> imports of `github.com/xmidt-org/dnstxtjwt` to `github.com/rdkcentral/dnstxtjwt`.

## Features

- Able to create a DNS TXT record from a []byte (presumed to be a JWT).
- Client is able to resolve and return the JWT if valid.

## Installation

To install the library, use `go get`:

```sh
go get github.com/rdkcentral/dnstxtjwt
```
