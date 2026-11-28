# Operation-Uptime

> Welcome to **Operation Uptime**, a repo documenting my personal homelab infrastructure.

Roughly 90% of the hardware in this project was once headed for the e-waste bin. It's been given a second life as a fully operational home network stack. I've bought a few things here and there, but the goal stays the same: build a fully functional homelab with services, VLANs, a VPN tunnel for remote access, and more, using hardware you may already have lying around.

## Disclaimer: Don't Sweat the Specifics

> "But Fluxxy, what do you mean?" Simply this: I care more about teaching you the concepts and the thought process than the exact tools. Maybe you prefer pfSense over OPNsense, or Lenovo mini PCs over Dell. That's fine. Use what you have and what you like.

## Who Is This For?

This is for the tinkerers and anyone who has ever thought about building their own homelab. We're going to go a step further than just setting up servers and take control of the home network itself. We'll start with the network and work our way up to running a couple of servers in their own homelab-specific VLAN.

## What You'll End Up With

- A router/firewall that you configured and control
- A segmented network with VLANs
- A VPN tunnel for remote access from anywhere
- A handful of self-hosted services running on your freshly built network
- *Optional:* The whole setup mounted in a 10-inch mini homelab rack by the time we're done

## Chapters

1. [Let's Build a Router!](docs/01-lets-build-a-router.md): Initial OPNsense configuration guide

## Contributing

Found a better way to do something, or got a different piece of junk working? Open an issue or a PR. I'd love to hear about it.

## License

Written content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code and configs are licensed under MIT.
