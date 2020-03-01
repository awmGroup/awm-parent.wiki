# 目录
- [1. 获取用户TOKEN](#1-获取用户TOKEN)

## 1-获取用户TOKEN
- Post http://{awm-gateway}/oauths/oauth/token
- 数据：
```json
{
"grant_type":"password",
"username":"username",
"password":"password",
"scope":"scope",
"client_id":"client_id",
"client_secret":"client_secret"
}
```
- 返回值：
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOlsib3JkZXIiXSwidXNlcl9uYW1lIjoiYWRtaW4iLCJzY29wZSI6WyJhbGwiXSwiZXhwIjoxNTgzMDY2MjQ3LCJ1c2VyTmFtZSI6ImFkbWluIiwiYXV0aG9yaXRpZXMiOlsi55So5oi3566h55CG5ZGYIiwi6LaF57qn566h55CG5ZGYIiwi5pON5L2c5p2D6ZmQ566h55CG5ZGYIiwi6LWE5rqQ566h55CG5ZGYIiwi5p-l55yL5ZGYIiwi6KeS6Imy566h55CG5ZGYIl0sImp0aSI6IjI2YWE5NzZkLTQ1MGYtNDAwNy1iNDBlLThmYjI0MTIzMmQzMiIsImNsaWVudF9pZCI6ImNsaWVudCJ9.Ec7VuBnBpiaXC3ZOsxmTddckxzHIX42RlT2MPghpdRg",
    "token_type": "bearer",
    "expires_in": 10742,
    "scope": "scope",
    "userName": "userName",
    "jti": "26aa976d-450f-4007-b40e-8fb241232d32"
}
```