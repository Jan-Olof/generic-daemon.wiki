### Store
```
Add-Migration -Name InitialStoreCreate -OutputDir store\context\migrations -Context EventStoreDbContext -Project functional.infrastructure -StartupProject functional.daemon -Verbose

Remove-Migration -Context EventStoreDbContext -Project functional.infrastructure -StartupProject functional.daemon -Verbose

Update-Database -Context EventStoreDbContext -Project functional.infrastructure -StartupProject functional.daemon -Verbose
```