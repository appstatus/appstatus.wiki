Appstatus is designed for Load balancer integration. 

## Loadbalancer configuration
The web interface (/status) can be configured for life checks performed by the loadbalancer.

This page returns 3 http status codes

| Code  |  Description |
|-------|--------------|
| 200   | Application is up, all checks (self tests) have been run and returned 'success' |
| 500   | Application is running, but is down because at least one self test has returned a fatal error |
| 503   | Application is up, but configured in maintenance mode |
| Other | Application is down, codes are returned by the application server |


