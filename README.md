# The-Parts-Bin

> Welcome to the Parts Bin, a repo where I document my personal infrastructure.

About 90 percent of the hardware used in this project was at one point heading for the e-waste bin, but it's been given new life as a fully operational home network stack. I've purchased a few things here and there, but the point remains the same: running a fully functional homelab with services, VLANs, a VPN tunnel for remote access, and more, using hardware you may just have lying around.

## So who is this all for anyway?

This one's for my tinkerers and anyone who wants to get more hands-on with the networking side of IT. Let's be real, with everything going on in the world, I think everyone should take a little more control of how they interact with the internet, and better yet, how the internet interacts with them. An ISP modem/router combo just isn't gonna cut it anymore.

## What you need

You're not gonna need much up front. We'll add a few more things as we go, but all you need to build your own router is:

- A device with **2 or more Ethernet ports** (a USB Ethernet adapter works if yours only has one)
- A **USB drive** you can flash OPNsense onto
- A little bit of time



## What you'll end up with

- A router/firewall you configured and control yourself
- A segmented network with VLANs
- A VPN tunnel for remote access from anywhere
- A handful of services self-hosted on your freshly built home network.
- Optional: I am gonna throw this badboy in a 10 inch mini homelab rack by the time we're thru with it.

## Chapters

1. [Let's Build a Router!](docs/01-lets-build-a-router.md): Initial OPNSense configuration guide.


## Contributing

Found a better way to do something, or got a different piece of junk working? Open an issue or a PR, I'd love to hear about it.

## License

Written content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code and configs are licensed under MIT.
