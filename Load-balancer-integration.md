Appstatus is designed for Load balancer integration. 

## Loadbalancer configuration
The web interface (http://<yourapplication>/status) can be configured for life checks performed by the loadbalancer.

This page returns 3 http status codes :

| Code  |  Description |
|-------|--------------|
| 200   | Application is up, all checks (self-tests) have been run and returned 'success' |
| 500   | Application is running, but is down because at least one self-test has returned a fatal error |
| 503   | Application is up, but configured in maintenance mode |
| Other | Application is down, codes are returned by the application server |

## Designing checks

Checks should only return FATAL when the application is unable to run. 

If the application is in a degraded state, checks should return a warning

## Maintenance mode

The status page allows an application to be  set in maintenance mode. It will return an error code even if checks are all OK. This should remove the application for any local balancing setup. 
