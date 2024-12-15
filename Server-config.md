_Random notes on hosting configurations for BANC_

## Web hosting

`radagast.hms.harvard.edu` is providing redirects for the various FANC & BANC hostnames.

A single [certbot](https://certbot.eff.org) certificate is expanded when adding new hostnames:

```
certbot --expand --nginx -d banc.community -d ng.banc.community -d ngl.banc.community -d fanc.community -d www.fanc.community -d ng.fanc.community -d ngstate.fanc.community -d paper.banc.community -d ngstate.banc.community
```

Existing SSL certificates can be shown with `sudo certbot certificates`.