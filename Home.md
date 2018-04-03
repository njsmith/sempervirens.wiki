Some useful links:

There are some reference documents in the [`docs/`](https://github.com/njsmith/sempervirens/tree/master/docs) directory in the source tree.

The etherpad from SciPy 2015 sprint: https://etherpad.mozilla.org/semper-sprint

The notes from the SciPy 2015 BoF: https://docs.google.com/document/d/1m26wKxzaYYbRUFt5HlirQLOgthFhNGuw6eg2riCVbds/edit?usp=sharing

Mozilla's telemetry project:
* http://telemetry.mozilla.org
* https://github.com/jupyter/notebook/pull/81#issuecomment-105131376
* https://www.mozilla.org/en-US/privacy/principles/
* https://www.mozilla.org/en-US/privacy/firefox/

Other projects that have done similar things:
* The Condor distributed batch system used several approaches, and they [wrote a paper about what worked](http://www3.nd.edu/~dthain/papers/measure-ccpe.pdf). There are lots of interesting tidbits in here, very much worth reading. E.g.: *"People that do not use the Condor software are much more likely to object to its data collection features"*, i.e., people seem to find data collection scarier in theory than in practice...
* GridFTP ([details](http://toolkit.globus.org/toolkit/docs/4.0/Usage_Stats.html) -- notably, *"We are using opt-out rather than opt-in. The reason is that we need this data - it is a requirement for funding."*)
* PsychoPy ([details](http://www.psychopy.org/usage.php) -- also opt-out; [code](https://github.com/psychopy/psychopy/blob/master/psychopy/web.py) -- lots of interesting work here to try and robustly find a way out of proxied networks)
* Caddy just announced they're adding telemetry: https://caddyserver.com/blog/caddy-0_11-telemetry

The Tor project has [written a paper on their principles for gathering metrics](https://www.freehaven.net/anonbib/#wecsr10measuring-tor). Their data is (much) more sensitive than ours, but still relevant.

Here's a project measuring the co-usage of different projects on the TACC supercomputer:
* https://www.tacc.utexas.edu/research-development/tacc-projects/xalt
* https://github.com/Fahey-McLay/xalt
* Discussion of design decisions around storing user data: https://github.com/Fahey-McLay/xalt/blob/master/doc/XALTDesignandInstallationManual-0.5.pdf
* Data browsing tool: http://scisoft-net-map.isri.cmu.edu:7777

Probably not useful to us, but interesting: https://www.chromium.org/developers/design-documents/rappor

More food for thought. Alex Gaynor's thoughts on [Telemetry for Open Source](https://alexgaynor.net/2015/sep/03/telemetry-for-open-source/)

A whole book on how to responsible handle data, aimed at people doing development work, but, uh, they mean something different by it. (NGOs and such who are working on economic development projects in marginalized communities): [Responsible Data Handbook](https://responsibledata.io/resources/handbook/). So lots of different issues, but there's a lot of thoughtful ideas here that might be useful nonetheless.

The [ecoutils](http://sedimental.org/managing_python_ecosystems.html) package knows how to introspect Python to figure out basic environmental stuff, designed for telemetry purposes.