# Tailscale

Have to use Tailscale for work. Problem is Tailscale uses an ungodly amount of
resources on Ubuntu to the point of rendering my system unresponsive. This is
all from default set-up/download.

Solution: Run with the following flags:

```
tailscale up --accept-routes --accept-dns=false
```

I'm not really sure what's going on here but `--accept-dns=false` prevents
Tailscale from overriding my own DNS configs (in `/etc/resolv.conf`) which would
render my network basically unusable without Tailscale.
