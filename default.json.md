{
  "session": {
    "redisConfig": {
      "host": "sessions-storage",
      "port": 6379
    },
    "ioRedisConfig": {
      "sentinels": [{ "host": "10.58.6.146", "port": 26379 }, { "host": "10.58.6.78", "port": 26379 }, { "host": "10.58.6.150", "port": 26379 }],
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
      "tokenURL": "https://gemsv2-qa-oauth.melco-resorts.com/oauth/token",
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
  "enforceCert": false,
  "endpointDomains": {
    "pitMgmt": "https://gemsv2-dev-pitmgnt-ui.melco-resorts.com/",
    "pitWebSocket": "https://gemsv2-dev-pit-patron-activity-composite.melco-resorts.com/",
    "cageMgmt": "https://gemsv2-dev-pitmgnt-cageapi.melco-resorts.com/",
    "cageMgmtDetail": "https://gemsv2-dev-pitmgnt-cage-ui.melco-resorts.com/",
    "cageMgmtPdf": "https://gemsv2-dev-pitmgnt-report.melco-resorts.com/",
    "nodejs": "https://gemsv2-dev-nodejsproxy.melco-resorts.com/",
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
    "printing": "http://g2-proxy/",
    "cage": "http://g2-proxy/",
    "location": "http://g2-proxy/",
    "locationmaintenance": "http://10.58.6.124:10060/",
    "locationmaintenanceproxy": "http://10.58.6.124:10080/"
  }
}