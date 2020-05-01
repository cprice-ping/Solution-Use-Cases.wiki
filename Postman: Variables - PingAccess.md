The Postman collections have a set variables that can be used to direct the calls to the proper environment and to inject specific configuration values.  

To override these variables, start with an Environment in the Postman App and modify to reflect your situation. This can be exported if you want to use the `Newman` methods of API calls.  

**Common Variables**

| Variable | Description | Default |
| -------- | ----------- | ------- |
| `pfAdminURL` | PingFed Administration URL | https://pingfederate:9999 |
| `paAdminURL` | PingDir Administration URL | https://pingaccess:9000 |
| `pfAdmin` | PingFed API Admin Account | `api-admin` |
| `paAdmin` | PingFed API Admin Account | `administrator` |
| `pfAdminPwd` | PingFed Admin Password| `{{globalPwd}}` |
| `paAdminPwd` | PingDir Admin Password| `{{globalPwd}}` |
| `globalPwd` | Common Password | `2FederateM0re` |
| `paVirtualHost` | PA Virtual Hostname | n/a |

**Note:** If the Use Case needs additional variables - they will be listed with the Use Case.