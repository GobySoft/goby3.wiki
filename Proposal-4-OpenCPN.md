[OpenCPN](https://opencpn.org/) is an excellent open source marine navigation and plotting tool. While the plugin API is less than ideal, we should find ways to integrate with it at multiple levels:

Proposed levels of implementation (from easiest to hardest):
1. Provide spoofed AIS output from Goby3 applications to feed directly into native AIS support in OpenCPN.
1. Write plugin that allows commands to be sent from OpenCPN to Goby3. Also allows richer data on vehicle types (especially marine vehicles).
1. Fork OpenCPN to do whatever we want that the plugin doesn't allow. I believe this is the approach that Riptide and Sea Machines took, and it would be good to follow up on their experiences and see if there's an opportunity for code reuse here.