## Deployment

Currently, HaloSir is deployed in a manual manner, by pulling the code directly on our server. We do, however, have a `systemd` unit file (`/etc/systemd/system/halosir.service`) that will get dependencies, compile and digest static files, then start the server in one command.

So now, deploying a new version needs:

1. SSH onto the server
2. `git pull`
3. `sudo systemctl restart halosir`

In the future we might use [distillery](https://github.com/bitwalker/distillery).

## Operation Links

Currently, we use Telegraf, InfluxDB and Chronograf for recording and displaying metrics, to view it you need to VPN/Shadowsocks to our server first, then you can view for example http://chronograf.ela.build/dashboards/1?ar=60000&tl=now%28%29%20-%201h

We use [Rollbar](https://rollbar.com) for error aggregation, the dashboard is at https://rollbar.com/aquarhead/HaloSir/