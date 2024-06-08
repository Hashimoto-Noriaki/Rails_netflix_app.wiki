### 以下のエラー
```
hashimotonoriaki@MacBook-Pro-3 rails_netflix_app % docker compose run web rails s
[+] Creating 1/0
 ✔ Container rails_netflix_app-database-1  Running                      0.0s 
=> Booting Puma
=> Rails 7.0.8.4 application starting in development 
=> Run `bin/rails server --help` for more startup options
A server is already running. Check /myapp/tmp/pids/server.pid.
Exiting
```

### 解決策
```
rm tmp/pids/server.pid
```
サーバー起動
```
docker compose run web rails s
```