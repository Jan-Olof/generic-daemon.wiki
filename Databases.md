```
Add-Migration -Name InitialStoreCreate -OutputDir store\context\migrations -Context GenericDbContext -Project functional.infrastructure -StartupProject functional.daemon -Verbose

Remove-Migration -Context GenericDbContext -Project functional.infrastructure -StartupProject functional.daemon -Verbose

Update-Database -Context GenericDbContext -Project functional.infrastructure -StartupProject functional.daemon -Verbose
```