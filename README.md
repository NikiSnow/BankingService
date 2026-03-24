Запуск сервиса
```
=== Secure Banking Service ===
HTTP endpoint: http://localhost:5000/BankService/http
TCP endpoint:  net.tcp://localhost:8090/BankService/tcp
Users: client/client123, operator/oper123, admin/admin123
```
ClientApp (роль: Client)
```
=== CLIENT APP (Role: Client) ===

--- GetServiceInfo (public, no auth) ---
  Secure Bank Service v2.0 | JWT Auth | Roles: Client, Operator, Administrator

--- Authenticate (client / client123) ---
  Token received! Expires: 13:32:58
  Roles: Client

--- GetMyAccount ---
  Account: ACC004
  Balance: 50000 EUR
  Blocked: True

--- GetMyTransactions (last 30 days) ---
  Found 3 transactions:
    #1: ACC001 -> ACC002 | 5000 | Перевод за услуги
    #2: ACC003 -> ACC001 | 15000 | Возврат средств
    #3: ACC001 -> ACC004 | 2000 | Пополнение EUR счёта

--- GetAllAccounts (should FAIL - Client has no access) ---
  ACCESS DENIED (expected): Access denied. Required roles: Operator, Administrator. Your roles: Client

--- BlockAccount (should FAIL - Client has no access) ---
  ACCESS DENIED (expected): Access denied. Required roles: Administrator. Your roles: Client

--- RefreshToken ---
  New token received! Expires: 13:32:58
```
OperatorApp (роль: Operator)
```
=== OPERATOR APP (Role: Operator) ===

--- Authenticate (operator / oper123) ---
  Token received! Roles: Operator

--- GetAllAccounts (Operator has access) ---
  Total accounts: 4
    ACC004 |        50000 EUR | Owner: client | Blocked: True
    ACC003 |      1000000 USD | Owner: admin | Blocked: False
    ACC002 |       320000 RUB | Owner: operator | Blocked: False
    ACC001 |       150000 RUB | Owner: client | Blocked: False

--- GetMyAccount ---
  My account: ACC002, Balance: 320000 RUB

--- BlockAccount (should FAIL - Operator has no access) ---
  ACCESS DENIED (expected): Access denied. Required roles: Administrator. Your roles: Operator
```
AdminApp (роль: Administrator, HTTP + TCP)
```
=== ADMIN APP (Role: Administrator) ===

--- Authenticate via HTTP (admin / admin123) ---
  [14:33:10] Authenticated OK. Roles: Administrator

--- GetAllAccounts via HTTP ---
  [14:33:10] Retrieved 4 accounts via HTTP
    ACC004 |        50000 EUR | Owner: client | Blocked: True
    ACC003 |      1000000 USD | Owner: admin | Blocked: False

--- BlockAccount ACC001 (block=true) via HTTP ---
  [14:33:10] BLOCKED ACC001 via HTTP

--- GetAllAccounts via TCP (verify block) ---
  [14:33:12] Retrieved 4 accounts via TCP
    ACC001 Blocked = True (expected: True)

--- UnblockAccount ACC001 (block=false) via TCP ---
  [14:33:12] UNBLOCKED ACC001 via TCP

=== PERFORMANCE COMPARISON: HTTP vs TCP ===
  [14:33:12] HTTP: 50 calls in 26 ms (0.5 ms/call)
  [14:33:12] TCP:  50 calls in 14 ms (0.3 ms/call)

=== ADMIN ACTION JOURNAL ===
  [14:33:10] Authenticated OK. Roles: Administrator
  [14:33:10] Retrieved 4 accounts via HTTP
  [14:33:10] BLOCKED ACC001 via HTTP
  [14:33:12] Retrieved 4 accounts via TCP
  [14:33:12] UNBLOCKED ACC001 via TCP
  [14:33:12] UNBLOCKED ACC004 via HTTP
  [14:33:12] HTTP: 50 calls in 26 ms (0.5 ms/call)
  [14:33:12] TCP:  50 calls in 14 ms (0.3 ms/call)
  [14:33:12] Token refreshed, expires: 13:33:12
```
Серверный аудит-лог (фрагмент)
```
AUDIT: [2026-03-23 11:32:58] Anonymous -> GetServiceInfo()
AUDIT: [2026-03-23 11:32:58] client [roles=Client] -> Authenticate() OK
AUDIT: [2026-03-23 11:32:58] client -> GetMyAccount() => ACC004
AUDIT: [2026-03-23 11:32:58] ACCESS DENIED: client [roles=Client] tried to access [Operator,Administrator]
AUDIT: [2026-03-23 11:33:05] operator [roles=Operator] -> Authenticate() OK
AUDIT: [2026-03-23 11:33:05] operator -> GetAllAccounts() => 4 accounts
AUDIT: [2026-03-23 11:33:05] ACCESS DENIED: operator [roles=Operator] tried to access [Administrator]
AUDIT: [2026-03-23 11:33:10] admin [roles=Administrator] -> Authenticate() OK
AUDIT: [2026-03-23 11:33:10] admin -> BlockAccount(ACC001, block=True)
AUDIT: [2026-03-23 11:33:12] admin -> BlockAccount(ACC001, block=False)
```
