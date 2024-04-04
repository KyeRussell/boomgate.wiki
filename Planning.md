# High-level plan

## State

* Each topmost-level entity (aside from the project as a whole) is the act of including a particular dependency.
  * This is as distinct from the dependency itself, because we want to report on risks associated with _how_ the dependency has been included. For example, an unsafe pin, not including hashes in `requirements.txt`, etc.
* Boomgate initially determines the overall state (i.e., goes through all dependency inclusions, pulls from remote APIs, etc).
  * What is pulled, precisely, could perhaps depend on the policy. We don't need to pull what we don't need (e.g. policy does not need anything from a project's VCS, so we don't pull it).
* The state would be augmented with inferences / determinations made by Boomgate, rather than just an amalgamation of results from different APIs. For example:
  * If a particular release distribution does not match what is in VCS, we note it.
  * If an author's email address's domain registration date is more recent than some recorded activity, we record it.

A completely hypothetical example of state:
```yaml
requirements.txt:
  - raw: "numpy>=1.19.5,<1.20.0"
    package:
      name: "numpy"
      description: Fundamental package for array computing in Python.
      links:
      - description: "Homepage"
        url:
        raw: "https://blah.numpy.org/foo/bar/baz?a=b#c"
        domain:
          name: blah.numpy.org
          is_root_domain: false
          web:
            https:
              enabled: true
              issuer: "Let's Encrypt"
          root_domain:
            name: numpy.org
            is_root_domain: true
            web:
              https:
                enabled: true
                issuer: "Let's Encrypt"
            nameservers: [ns1.amazonaws.com, ns2.amazonaws.com]
            mx:
              - preference: 10
                exchange: mx1.amazonaws.com
              - preference: 20
                exchange: mx2.amazonaws.com
            registered_at: "2023-01-01T04:20:00Z"
            registrar: "Amazon Registrar, Inc."
            dnssec_signed: false
        path:
          raw: /foo/bar/baz
          segments: [foo, bar, baz]
        query:
          raw: a=b
          parameters:
            - key: a
              value: b
        fragment:
          raw: c
          identifier: c
      - description: "Source"
        # ...
      releases:
        - version: "1.19.5"
          released_at: "2023-01-01T04:20:00Z"
          released_by: "NumPy Developers"
          released_via: "GitHub"
          released_via_url: "..."
        - version: "1.19.4"
          # ...
    versionn_selector:
      is_pinned: true
      is_exact: false
      has_upper_bound: true
      upper_bound: "1.20.0"
      has_lower_bound: true
      lower_bound: "1.19.5"
      is_ecosystem_immutable: false
      has_hash: false
      hash: null
      resolves_to: "1.19.5"
    version:
      raw: "1.19.5"
      semver:
        is_semver_format: true
        major: 1
        minor: 19
        patch: 5
      pep440:
        is_pep440_format: true
        epoch: 1
        release: "1.19.5"
        is_pre_release: false
        pre_release_segment: null
        # ...
```

### Standardisation
We'll need to strike some sort of balance between having a unified interface (thus allowing multi-ecosystem projects to define a common set of policies), vs the reality that each ecosystem has different functionality/mechanics, and it's almost certain that someone will want to create a policy pertaining to some unique aspect of a particular ecosystem.

Off the top of my head, an idea might be to have a common interface that attempts to standardise rules across different ecosystems, + the ability to write a policy based on a more 1:1 representation of an ecosystem's unique nature. 

As an MVP, perhaps we don't need a common interface. That could be built in once we build a better understanding of the differences between different ecosystems.

## Policies
Ignoring longitudinal / delta tracking momentarily, an individual policy would essentially be a path to some sort of property, and a condition.

For example:
```yaml
- name: Author email domain must be registered
  rule:
    - inclusion: "*"
      path: "**.author.email.domain.is_registered"
      value: true
```