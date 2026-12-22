# Srimukh Yerneni

I'm a security-focused systems engineer and independent researcher in Austin, Texas. I've spent 11+ years building and securing cloud infrastructure, healthcare applications, and AI systems.

- **AI security** · I built a policy layer with Open Policy Agent and Rego that checks every model and tool call in a healthcare AI workflow. Each agent can use only the tools its policy allows.
- **Open source** · I [contributed a fix to CBOMkit Theia](https://github.com/cbomkit/cbomkit-theia/pull/260) so its scanner can identify post-quantum keys in PEM files without exposing private key material.

## Current research

**If a container image ships with a library that supports post-quantum key exchange, will its server actually use it?**

In [Post-quantum key exchange in container images](https://github.com/Srimukh99/pqc-container-readiness), I test live TLS and SSH connections and compare the results with inventories from three cryptography scanning tools. The repository includes the measurement harness, raw results, and analysis code.

## Selected projects

| Project | What I built |
| --- | --- |
| [Rubric](https://github.com/Srimukh99/rubric) | A set of 14 engineering skills for coding agents, with automated checks that flag weakened tests and catch secrets before a commit. |
| [I-Guard](https://github.com/Srimukh99/I-Guard) | A video pipeline for detecting violence and weapons on NVIDIA Jetson devices using DeepStream and TensorRT. |
| [Mitron FM](https://github.com/Srimukh99/mitron-fm) | An Indian radio player for the Tesla browser. Choose a language, tap a station, and save favorites on the device. [Listen live ↗](https://srimukh99.github.io/mitron-fm/) |
