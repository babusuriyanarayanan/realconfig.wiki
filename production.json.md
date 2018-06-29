{
  "session": {
    "redisConfig": {
      "host": "sessions-storage",
      "port": 6379
    },
    "ioRedisConfig": {
      "sentinels": [{ "host": "10.102.28.190", "port": 26379 }, { "host": "10.102.28.190", "port": 26379 }, { "host": "10.102.28.190", "port": 26379 }],
      "name": "mymaster"
    },
    "secret": "temporarysessionkey"
  },
  "expressServer": {
    "port": 9000,
    "sslport": 9001
  },
  "microservices": {
    "menuProfile": "http://g2-proxy/api/proxy/v1/rbac/resourceGroups",
    "permissions": "http://g2-proxy/api/proxy/v1/rbac/permissions",
    "oauth": {
      "tokenURL": "http://g2-oauth2-server/oauth/token",
      "authorizationDigest": "Basic bWNlLWdlbXMtc2VjdXJlZDpwYXNzdzByZA==",
      "formData": {
        "client_id": "mce-gems-secured",
        "client_secret": "passw0rd",
        "client_scope": "write",
        "grant_type": "password",
        "username": "",
        "password": ""
      }
    }
  },
  "supervisorUserRoles": ["GEMS SUPER USER", "Corp - Table Games - Supervisor", "Corp - IT Super User", "Corp - Cage - Manager", "Corp - Cage - Shift Manager"],
  "cors": {
    "domainSuffix": ".melco-resorts.com"
  },
  "expiryTime": {
    "access_token": 3600,
    "employee_data": 7200
  },
  "enforceCert": true,
  "endpointDomains": {
    "cageMgmt": "https://g2preprod-cage-api.melco-resorts.com/",
    "cageMgmtDetail": "https://gemsv2-sit-cage-st1.melco-resorts.com/",
    "cageMgmtPdf": "https://gemsv2-sit-report-st3.melco-resorts.com/",
    "nodejs": "https://g2-ui-proxy.melco-resorts.com/",
    "patron": "http://techrefresh-patron-mgnt-api/",
    "promotion": "http://techrefresh-promotion-api/",
    "report": "http://techrefresh-report-api/",
    "loyalty": "http://techrefresh-loyalty-api/",
    "storage": "http://techrefresh-storage-api/",
    "voucher": "http://techrefresh-voucher-api/",
    "creditControl": "http://techrefresh-credit-api/",
    "itadmin": "http://techrefresh-itadmin-api/",
    "directOffer": "http://techrefresh-directoffer-api/",
    "config": "http://techrefresh-config-server/",
    "printing": "http://g2-printer/",
    "cage": "http://g2-proxy/",
    "location": "http://g2-proxy/",
    "locationmaintenance": "http://gems-api-maintenance/",
    "locationmaintenanceproxy": "http://g2-proxy/"
  }
}