PingIntelligence for APIs is a Ping Product that can be used to discover traffic and attacks being aimed at APIs.

PingAccess as an API Proxy can utilize PI Sideband for both generating the PI Dashboard and for enforcing Blocking decisions from PI. The integration is a Third Party rule that points PA to a PI API Security Enforcer (ASE)

This Collection adds:
* Third Party Service -- (`PI Sideband` --> https://pi-ase.ping-demos.com)
* PingItelligence Rule (`PI Sideband`)
* Adds the rule to all API applications

**Note:** You will need a valid ASE Token value

### Pre-Requisites
**Software:**
* PingAccess 6.0+
* [Optional] PingIntelligence 4.1.1+

**Server Profile:** N/A

**Environment Variables:**
* [Postman: PingAccess](https://github.com/cprice-ping/Solution-Use-Cases/wiki/Postman:-PingAccess)

**Use Case Variables**
| Variable | Description | Default | Values |
| -------- | ----------- | ------- | ------ |
| `aseTarget` | Location of ASE service | `pi-ase.ping-demos.com:443` | |
| `aseToken` | ASE Sideband Token | `YourASEToken` | |
 
[Collection Documentation](https://documenter.getpostman.com/view/1239082/SzmZcLNJ)

### Deployment
[Sample Environment File](postman_vars_env_sample.json)

**Postman Collection**  
[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/0df5f7c3de1af5b58443)


**Postman Newman**  
`newman run https://www.getpostman.com/collections/0df5f7c3de1af5b58443 -e postman_vars.json --insecure --ignore-redirects`

**Newman - Docker**  
`docker run -d postman/newman run https://www.getpostman.com/collections/0df5f7c3de1af5b58443 -e postman_vars.json --insecure --ignore-redirects -v ./postman_vars.json:/etc/newman/postman_vars.json`

**YAML**
```
newman:
    image: postman/newman
    command: run https://www.getpostman.com/collections/0df5f7c3de1af5b58443 -e postman_vars.json --insecure --ignore-redirects
    volumes:
        # An environment file should be injected into the image - this file should contain your specfic info and secrets
        - ./postman_vars.json:/etc/newman/postman_vars.json
```