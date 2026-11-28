# The-Parts-Bin

> Welcome to the Parts Bin, a repo where I document my personal homelab infrastructure.

About 90 percent of the hardware used in this project was at one point heading for the e-waste bin, but it's been given new life as a fully operational home network stack. I've purchased a few things here and there, but the point remains the same: running a fully functional homelab with services, VLANs, a VPN tunnel for remote access, and more, using hardware you may just have lying around.

## Disclaimer: don't get too caught up on the specifics here

> "But Fluxxy, what do you mean?" What I mean is I am more worried about teaching you the CONCEPTS. The thought processes. Maybe you like pfSense better than OPNsense, or Lenovo mini PCs vs Dell. It doesn't matter, use what you have.

## So who is this all for anyway?

This one's for my tinkerers and anyone who has thought about building their own homelab. We're going to take it a step further and not only build out a homelab but also take our home network infrastructure into our own hands as well. We'll start with the network and work our way up to running a couple of servers in their own homelab specific VLAN.

## What you'll end up with

- A router/firewall you configured and control yourself
- A segmented network with VLANs
- A VPN tunnel for remote access from anywhere
- A handful of services self-hosted on your freshly built home network
- Optional: I am gonna throw this bad boy in a 10 inch mini homelab rack by the time we're thru with it.

## Chapters

1. [Let's Build a Router!](docs/01-lets-build-a-router.md): Initial OPNsense configuration guide.

## Contributing

Found a better way to do something, or got a different piece of junk working? Open an issue or a PR, I'd love to hear about it.

## License

Written content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code and configs are licensed under MIT.
