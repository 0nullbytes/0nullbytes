# 1. Increase Shards
```
curl -k -u admin:<ADMIN_PASSWORD> -X PUT "https://10.0.11.248:9200/_cluster/settings" -H 'Content-Type: application/json' -d'
{
  "persistent": {
    "cluster.max_shards_per_node": "3000"
  }
}'
```

# 2. Implement ILM (365)
```
curl -k -u admin:<ADMIN_PASSWORD> -X PUT "https://10.0.11.248:9200/_plugins/_ism/policies/wazuh-alerts-policy" -H 'Content-Type: application/json' -d'
{
  "policy": {
    "description": "Delete wazuh-alerts indices older than 365 days",
    "default_state": "active",
    "states": [
      {
        "name": "active",
        "actions": [],
        "transitions": [
          {
            "state_name": "delete",
            "conditions": {
              "min_index_age": "365d"
            }
          }
        ]
      },
      {
        "name": "delete",
        "actions": [
          {
            "delete": {}
          }
        ],
        "transitions": []
      }
    ]
  }
}'

# Apply policy to wazuh-alerts indices
curl -k -u admin:<ADMIN_PASSWORD> -X PUT "https://10.0.11.248:9200/_index_template/wazuh-alerts-template" -H 'Content-Type: application/json' -d'
{
  "index_patterns": ["wazuh-alerts-*"],
  "template": {
    "settings": {
      "plugins.index_state_management.policy_id": "wazuh-alerts-policy"
    }
  }
}'
```

# Check plugins
```
curl -XGET "https://10.0.11.248:9200/_cat/plugins?v" -u admin:<ADMIN_PASSWORD> --insecure

```

# Add a Role
(some roles not available on GUI
e.g. to add `cluster:admin/opensearch/alerting/remote/indexes/get`;
```
curl -XPATCH "https://localhost:9200/_plugins/_security/api/roles/socteam" \
  -u admin:admin \
  --insecure \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "op": "add",
      "path": "/cluster_permissions/-",
      "value": "cluster:admin/opensearch/alerting/remote/indexes/get"
    }
  ]'
```
