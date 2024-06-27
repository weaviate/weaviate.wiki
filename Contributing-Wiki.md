Work in progress, see https://weaviate.io/developers/contributor-guide for existing contributor guide. This content may move to weaviate.io or elsewhere eventually, but putting it here for now.

# Architecture

https://weaviate.io/developers/weaviate/concepts

# How To

[[How To: Add a New HTTP Endpoint]]

Add a new gRPC Endpoint

Add Logs

Add Metrics

Add Tests

Debug

Add a New Vector Index

# Code Structure

https://weaviate.io/developers/contributor-guide/weaviate-core/structure

See code comments and tests for each package
- open code in editor
- run `go doc adapters/handlers/rest`, replacing the package path
- go to https://pkg.go.dev/github.com/weaviate/weaviate

TODO update code comments for all these

adapters/clients

adapters/handlers/graphql

adapters/handlers/grpc

adapters/handlers/rest

adapters/repos/db

adapters/repos/schema

ci

client

cluster

cmd/weaviate-server

entities

openapi-specs

test

tools

usecases

TODO add any top level files?

# Life Of

Schema Change

Startup

Collections (Classes)

Objects/Vectors

Tenants

Reading/Writing to/from Replicas

Read Repair

Async Replication

Backup/Restore

Version Upgrade/Downgrade