Explains how cluster.Raft Execute and similar operations work.

<details>
<summary>Weaviate commit/version information</summary>
commit ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff (HEAD -> main, origin/main, origin/HEAD)
Date:   Thu Jun 27 17:21:28 2024 +0200
git describe       
v1.25.5-178-gae0d0e7e6
</details>

Prerequisites
- Understand [[Raft|https://raft.github.io/]] ([[paper|https://raft.github.io/raft.pdf]]) at a high-level
- Familiar with Weaviate [[collections|https://weaviate.io/developers/weaviate/config-refs/schema#introduction]], [[tenants|https://weaviate.io/developers/weaviate/manage-data/multi-tenancy]], and [[shards|https://weaviate.io/developers/weaviate/concepts/cluster]] (note, collections are referred to as classes within the Weaviate codebase).

The [[cluster.Raft|https://github.com/weaviate/weaviate/blob/ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff/cluster/raft.go#L26]] struct allows for modifying or querying class/shard/tenant/cluster state. The [[Execute|https://github.com/weaviate/weaviate/blob/ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff/cluster/raft_apply_endpoints.go#L196]] operation commits the request to the Raft log (which is sequential at the cluster level) while the [[Query|https://github.com/weaviate/weaviate/blob/ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff/cluster/raft_query_endpoints.go#L214]] operation uses the node's current local schema (or optionally waits for a specified schema version).

The cluster.Raft struct implements the [[usecases/schema.SchemaManager|https://github.com/weaviate/weaviate/blob/ae0d0e7e62d8e0fd8b40d2e66be056801ae81eff/usecases/schema/handler.go#L38]] interface, which exposes the class/tenant/shard operations that we'll be focusing on here as those operations are run via Execute. The current execute operations are AddClass, UpdateClass, DeleteClass, RestoreClass, AddProperty, UpdateShardStatus, AddTenants, UpdateTenants, DeleteTenants, UpdateTenantsProcess, and StoreSchemaV1.

Let's walk through the "life" or sequence of events that happens via execute when these functions are called. We're going to use a 3 node cluster with a Coordinator, Leader, and Follower.

```mermaid
sequenceDiagram
  participant c as Coordinator
  participant l as Leader
  participant f as Follower
  c->>c: cluster.Raft.AddClass
  c->>c: cluster.Raft.Execute
  c->>l: cluster/rpc.Client.Apply
  l->>l: cluster/rpc.Server.Apply
  l->>l: cluster.Raft.Execute
  l->>l: cluster.Store.Execute
  l->>l: hashicorp/raft.Apply
  par Raft apply on coordinator (in parallel/async)
    c->>c: cluster.Store.Apply
  and Raft apply on leader (in parallel/async)
    l->>l: cluster.Store.Apply
  and Raft apply on follower (in parallel/async)
    f->>f: cluster.Store.Apply
  end
```

TODO explain restarts (last applied index)

TODO show schema/store updates


TODO walk through what happens when things go wrong (slow apply, flaky apply, deterministic apply failure, network partition both sides, new leader election, snapshot, recovery/catch up, diff results on diff nodes, concurrent "conflicting" applies)