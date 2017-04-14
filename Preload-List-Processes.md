# Updating the Chromium preload list

1. Edit [`net/http/transport_security_state_static.json`](https://cs.chromium.org/chromium/src/net/http/transport_security_state_static.json)
2. Re-generate the binary data in `transport_security_state_static.h`:

Commands:

    ninja -C out/Release transport_security_state_generator
    ./out/Release/domain_security_preload_generator
      net/http/transport_security_state_static.json
      net/http/transport_security_state_static.pins
      net/tools/domain_security_preload_generator/resources/transport_security_state_static.template
      net/http/transport_security_state_static.h

Until [Chromium issue #595493](https://bugs.chromium.org/p/chromium/issues/detail?id=595493) is fixed, this should be done once per Chromium release, just before branch. This change should include bulk entries as well as any manual additions or edits.

3. Upload the CL.

Command:

    git cl upload --gerrit

## Bulk HSTS entries

In order to add pending domains from [`hstspreload.org/api/v2/pending`](https://hstspreload.org/api/v2/pending):

1. Install the `hstspreload` commandline tool.

Command:

    go get github.com/chromium/hstspreload/...

2. Scan pending domains for requirements.

Command:

    hstspreload scan-pending

4. Take all domains with no errors (keeping them sorted by name), and add them before the `END OF BULK ENTRIES` section of [`net/http/transport_security_state_static.json`](https://cs.chromium.org/chromium/src/net/http/transport_security_state_static.json)
5. Update the list using the steps in the `Updating the Chromium preload list` section.

# Removals

Removal requests are sent to [the contact address at the bottom of hstspreload.org](https://hstspreload.org/#contact). People with `@chromium.org` can access these [in the corresponding Google Group](
https://groups.google.com/a/chromium.org/forum/#!forum/hstspreload). The preload list maintainer should subscribe and respond to these emails regularly.

If a domain passes the removal requirements, it can be removed from the preload list using the `Updating the Chromium preload list` steps above.

## Removal Requirements

The [preferred way to validate a removal request](https://hstspreload.org/#removal) is to check that the site is no longer asking to be preloaded. Since headers sometimes get dropped due to bugs, we currently require:

- The response from the root path includes an `Strict-Transport-Security` header that is valid, but does *not* include the `preload` directive.

If a site does not support HTTPS at all anymore, there are alternative methods of validation. These should be avoided when possible, especially if the site still responds over HTTPS or if it appears to be a high-profile domain.

- DNS validation (see below).
- An email sent to the `whois` contact email address (and no one else) asking the site owner to verify the request.

# DNS Validation

To validate the request for a domain using DNS:

1. Generate a random token:

Command:

    openssl rand -hex 16

2. Ask the requestor for a DNS `TXT` record for the domain in question, with the value `Preload List Validation: [token goes here]`