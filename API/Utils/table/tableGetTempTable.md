Return an already created table, or a new one if the pool is empty

```lua
TRP3_API.utils.table.getTempTable()
```

**It is extremely important to [release the table](tableReleaseTempTable) when you are finished using it!**

## Returns

- `temp_table`: an empty temporary table