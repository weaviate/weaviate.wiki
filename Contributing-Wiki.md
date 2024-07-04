Work in progress, see https://weaviate.io/developers/contributor-guide for existing contributor guide. This content may move to weaviate.io or elsewhere eventually, but putting it here for now.

Note, all of these docs will get out of date and I don't expect them to be proactively updated for every code change. These are optional extra documentation for people who want to share knowledge. I believe documented knowledge which is sometimes out of date is still better than not having that, depending on how much time is put into creating it. I'm hopeful that together can can "lazily" update these docs as it's useful to us.

# How To

[[How To: Add a New HTTP Endpoint]]

Add a new gRPC Endpoint

Add Logs

Add Metrics

Add Tests

Debug

Add a New Vector Index

# Architecture

https://weaviate.io/developers/weaviate/concepts

## Shard/Tenant Disk Layout

TODO LSMs, HNSW, etc

# Project Structure

## Go Packages

https://pkg.go.dev/github.com/weaviate/weaviate

https://weaviate.io/developers/contributor-guide/weaviate-core/structure

See code comments and tests for each package
- open code in editor
- run `go doc adapters/handlers/rest`, replacing the package path
- run `godoc`

TODO update code comments for all packages (starting with [[adapters/clients|https://github.com/weaviate/weaviate/tree/main/adapters/clients]])

TODO mention packages which wont have package docs like entities/grpc/etc

## CI/CD

ci TODO

## OpenAPI

openapi-specs

## Tools

tools

TODO other?

# Life Of

[[Life of a cluster.Raft Execute Operation]]

SchemaReader Operation

Startup

Collections (Classes)

Objects/Vectors

Tenants

Reading/Writing to/from Replicas

Read Repair

Async Replication

Backup/Restore

Version Upgrade/Downgrade