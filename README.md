# Hi, I'm Justin Gorny

I'm a senior infrastructure engineer at HeroDevs. I build infrastructure for products like Never-Ending Support (NES), which delivers security patches for open source software after upstream support ends. [How NES works](https://www.herodevs.com/never-ending-support)

## What I'm building

My focus is developer experience and site reliability on AWS and Kubernetes. I work on the CI/CD pipelines developers use to ship a change and the observability tools that help the engineer on call figure out what happened afterward.

A few examples from our public Helm charts give you a feel for the work.

- **Release automation.** A change to one chart could trigger a major version bump for another. I fixed the release workflow so each chart gets its version from its own history. [See the fix](https://github.com/neverendingsupport/helm-charts/pull/189)
- **Observability.** I added support for defining Prometheus alerts alongside a service's deployment settings, so teams can ship an alert with the change it monitors. [See an example alert](https://github.com/neverendingsupport/helm-charts/pull/117/files)
- **Kubernetes reliability.** I added PodDisruptionBudget support so teams can specify how many replicas should stay available when a node is drained for maintenance. [See the chart configuration](https://github.com/neverendingsupport/helm-charts/pull/179)

You can also find me on [LinkedIn](https://www.linkedin.com/in/justingorny/).
