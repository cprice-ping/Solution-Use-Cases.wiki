The Postman collections have a set variables that can be used to direct the calls to the proper environment and to inject specific configuration values.  

To override these variables, start with an Environment in the Postman App and modify to reflect your situation. This can be exported if you want to use the `Newman` methods of API calls.  

**Common Variables -- PingFederate**

| Variable | Description | Default |
| -------- | ----------- | ------- |
| `pfAdminURL` | PingFed Administration URL | https://pingfederate:9999 |
| `pfAdmin` | PingFed API Admin Account | `api-admin` |
| `pfAdminPwd` | PingFed Admin Password| `{{globalPwd}}` |
| `globalPwd` | Common Password | `2FederateM0re` |
| `pingID` | PingID Properties File (single line) | `#Auto-Generated from PingOne, downloaded by id=[000000] email=[bogus@anywhere.com] #Mon Oct 07 12:36:37 MDT 2019 use_base64_key=ThisIsNotARealKey use_signature=true token=ThisIsABadToken idp_url=https://idpxnyl3m.pingidentity.com/pingid org_alias=YourOrgIsInYourPropertiesFile admin_url=https://idpxnyl3m.pingidentity.com/pingid authenticator_url=https://authenticator.pingone.com/pingid/ppm` |

**Note:** If the Use Case needs additional variables - they will be listed with the Use Case.