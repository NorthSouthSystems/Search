# NorthSouthSystems.Search

This .NET library is a high performance in-memory search framework capable of filtering and faceting data using unknown
combinations of compressed bit vector indices. Bit vector implementations can be found in the
NorthSouthSystems.BitVectors.* libraries.

## Insertion order

Use `SortFifo()` for oldest first (the default) or `SortLifo()` for newest first.
Updating an item or removing and re-adding it makes it the newest item. `Optimize()` preserves this order.

```csharp
var oldest = engine.CreateQuery().SortFifo().Execute(0, 10);
var newest = engine.CreateQuery().SortLifo().Execute(0, 10);
```

After a catalog `Sort(...)`, insertion order breaks ties within each group. Choose at most one
of `SortFifo()`, `SortLifo()` and `SortPrimaryKey(...)` as the final sort.
