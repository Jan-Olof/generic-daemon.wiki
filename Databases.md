```
Add-Migration -Name InitialStoreCreate -OutputDir Store\Context\Migrations -Context GenericDbContext -Project Functional.Infrastructure -StartupProject Functional.Daemon -Verbose

Remove-Migration -Context GenericDbContext -Project Functional.Infrastructure -StartupProject Functional.Daemon -Verbose

Update-Database -Context GenericDbContext -Project Functional.Infrastructure -StartupProject Functional.Daemon -Verbose
```