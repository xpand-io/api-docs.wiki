### POST /api/v1/background_check_reports/VENDOR_NAME

Allows background check vendors to push Xpand a list of updated Report IDs when there is an update in their systems. VENDOR_NAME will be unique to the Background Check provider.

**Sample Payload**
```json
{
 "data": {
   "ReportIDs": [266,267]
 }
}
```

**Sample Request**

```shell
curl -v -X POST https://domain-staging.xpand.io/api/v1/background_check_reports/VENDOR_NAME -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token YOUR_API_KEY" -d '
{
  "data": {
    "ReportIDs": [266,267]
  }
}'
```