# Account Transfers & Ledger Bank Misr
ASP.NET Core 8 + SQL Server API, Angular 21 client.

## Setup
1. Install the .NET 8 SDK, SQL Server Express and Node.js 22 LTS.
2. Set your server name in `appsettings.json`. The tables and seed data are created on first run.
   If a `BankMisr` database already has other tables, use a new database name.
3. API: run the web project in Visual Studio (http://localhost:5081/swagger).
4. UI: `cd client`, `npm install`, `npm start`, then open http://localhost:4200.

Tests: Test Explorer in Visual Studio, or `dotnet test`.

Admin: `admin` / `Admin@123` (demo only).
Demo users: `user1001` to `user1004`, password `User@123`.
There is no registration. The admin creates users; each new normal user gets a new account with a unique number.

## Assumptions
- Amounts are whole EGP. One user per account.
- Users send only from their own account; admins cannot make transfers.
- An opening balance is not listed as a transaction.
- No foreign keys: the code checks that records exist.

## Concurrency and retries
Balance is a concurrency token. If two transfers read the same old balance, only the first saves;
the second rolls back and returns 409, so the client can retry.
A repeated `Idempotency-Key` returns the first transfer without moving money again.

## With more time
Migrations, decimal amounts, secrets outside appsettings, login rate limiting, a service layer,
UI tests, Docker, and an upgrade to .NET 10.
