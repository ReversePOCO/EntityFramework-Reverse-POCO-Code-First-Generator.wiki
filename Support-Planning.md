Reverse POCO supports EF releases in line with Microsoft's support lifecycle.

| Release     | Supported Until      | EFRPG versions that target it |
|-------------|----------------------|-------------------------------|
| EF Core 11  | November 10, 2028    | 4.0.56+                       |
| EF Core 10  | November 10, 2028    | 4.0.0+                        |
| EF Core 9   | November 10, 2026    | 3.12.0+, 4.0.56               |
| EF Core 8   | November 10, 2026    | 3.12.0+, 4.0.56               |
| EF Core 7   | May 14, 2024         | 3.9.0                         |
| EF Core 6   | November 12, 2024    | 3.10.0                        |
| EF Core 5   | May 10, 2022         | 3.8.4                         |
| EF Core 3   | December 13, 2022    | 3.9.0                         |
| EF Core 2   | December 23, 2019    | 3.8.4                         |
| EF 6        | No end date          | 3.12.0+, 4.0.0+               |

> When a version of EF Core reaches end-of-life, it will no longer receive enhancements or bug fixes in EFRPG. The last EFRPG version that targets that EF release is noted above.

**v4 has `TemplateType` values for EF 6 and EF Core 8, 9, 10 and 11 only.** There is no EF Core 7 or earlier template in v4; if you need one, stay on the v3 release named above. `DatabaseType.SqlCe` is also gone - see [Upgrading from v3 to v4](Upgrading-from-v3-to-v4).

## References

- [EF Core releases and planning](https://learn.microsoft.com/en-gb/ef/core/what-is-new/)
- [.NET release schedule](https://dotnet.microsoft.com/en-us/platform/support/policy)
