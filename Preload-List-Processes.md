This document assumes familiarity with the Chromium HSTS preload list. For background, see:

- https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security
- https://www.chromium.org/hsts
- https://hstspreload.org/
- https://tools.ietf.org/html/rfc6797

# Updating the Chromium preload list

This requires editing [`net/http/transport_security_state_static.json`](https://cs.chromium.org/chromium/src/net/http/transport_security_state_static.json) in a [Chromium checkout](https://chromium.googlesource.com/chromium/src/+/master/docs/#Checking-Out-and-Building). See [this gist](https://gist.github.com/lgarron/73cf22ed381ef9786739ee5abd816c59) for how to do an efficient partial checkout of just the folder that contains the preload list.

The list should be updated with entries from https://hstspreload.org/api/v2/pending at least once once per Chromium release. This change should include bulk entries as well as any manual additions or edits.

See https://www.chromium.org/developers/contributing-code for instructions on how to contribute to Chromium.

# Updating Bulk HSTS entries

`roll_preload_list.py` handles [pending bulk removals](https://hstspreload.org/api/v2/pending-removal) and  [pending bulk additions](https://hstspreload.org/api/v2/pending):

    # Get the latest tools.
    go get -u github.com/chromium/hstspreload.org/...

    # Modify folder to taste.
    SCAN_FOLDER_TODAY="$HOME/hstspreload-scans/"$(date "+%Y-%m-%d")
    mkdir -p "$SCAN_FOLDER_TODAY"
    hstspreload scan-pending | tee "$SCAN_FOLDER_TODAY/pending.json"

    cd chromium/src
    python \
      "$GOPATH/src/github.com/chromium/hstspreload.org/scripts/roll_preload_list.py" \
      "net/http/transport_security_state_static.json" \
      "$SCAN_FOLDER_TODAY/pending.json" \
      "$SCAN_FOLDER_TODAY/rejections.json"

Ideally, the domains in `rejections.json` should be set to `rejected` at hstspreload.org, but this is not automated yet.

We hope to automate this whole process some date: [crbug.com/736188](https://crbug.com/736188)

2. Scan pending domains for requirements.

Command:

    hstspreload scan-pending

3. Take all domains that have an empty list of errors, and add them before the `END OF BULK ENTRIES` section of [`net/http/transport_security_state_static.json`](https://cs.chromium.org/chromium/src/net/http/transport_security_state_static.json) in alphabetical order.
4. Update the binary data using the steps in the `Updating the Chromium preload list` section.

# Manual HSTS entries

We strongly encourage site operators to preload using the automated form at https://hstspreload.org/ – it instantly checks for requirements and best-practices, and allows submitting entries directly. At a rate approaching thousands of submissions per month, this also saves a lot of email for the preload list maintainer.

There are various reasons site operators might not be able to meet the automated requirements. Usually, the site *should* be updated to meet them, but sometimes we need to accommodate exceptions.

New manual entries (or manual edits to existing bulk entries) should be placed in the section with the end comment `END OF MANUAL ENTRIES`.

## Requirements for manual HSTS entries

Each entry in the preload list takes up space in the browser binary, and each manual entry requires manual maintenance work (must be added by hand, and can't be pruned automatically). Therefore, we need to be conservative about allowing exceptions:

- Preloading the site should have some benefit to users. Good examples of this are:
  - Sites with many users.
  - Security- or privacy-sensitive sites (e.g. banks, health sites, shopping sites, social networks).
- There should be a *technical* reason the site can't meet the automated requirements.
- Unless there is high user benefit, we should not preload a large number of subdomains for a given domain. (Keep in mind: each byte added to Chrome generates gigabytes of global download bandwidth for every future release).

A site should also pass as many requirements as possible, with a specific reason for each requirement that cannot be met. To check requirements, use the form at [`hstspreload.org`](https://hstspreload.org), or use the commandline tool:

    hstspreload preloadabledomain example.com

Examples of valid reasons:

- A large, old site can't move their top domain to `includeSubDomains` at once, and temporarily wants to preload sensitive subdomains like `www.example.com` or `login.example.com`. (In this case, it's also fine to add an entry for the eTLD+1 without `includeSubDomains`.)
- The preload list scanner has a bug that prevents connecting to a domain. (For example, the scanner was [incompatible with some HTTP/2 sites](https://github.com/chromium/hstspreload.org/issues/57) for half a year.) In this case, if Chrome and [SSL Labs](https://www.ssllabs.com/ssltest/) can connect to the site and verify that it has reasonable modern TLS support, the requirements can be checked manually. Sometimes running `hstspreload +d` locally on Mac/Linux allows checking domains that the live `hstspreload.org` site fails on.
- The public suffix list data used by the requirements scanner is stale, and we need to waive a spurious `internal.domain.name.cannot_compute_etld1` error.
- A university department wants to preload their subdomain even if the university domain is not an eTLD+1.
- An eTLD operator wants to preload an entire eTLD. We like this! (It's just not automated.)

The following are NOT valid reasons:

- Skipping any requirements for performance reasons. (It is possible to write a performant site that meets all requirements).
  - In particular, we will not support waiving a `redirects.http.first_redirect.insecure` error for any new entries until [Chromium issue #626180](https://bugs.chromium.org/p/chromium/issues/detail?id=626180) has a solution.
- A site operator wants to preload a domain without `includeSubDomains`, and cannot provide an example of a subdomain that is not ready for preloading (along with a good technical reason for why supporting HTTPS for it is difficult).
- The site is not publicly accessible to most browser end-users for the same reason the scanner can't access it (e.g. internal corporate sites, sites without public DNS records).
- A site operator doesn't want to meet certain requirements, and cannot articulate why.

# Removals

The recommended removal process is to use the form at [hstspreload.org/removal/](https://hstspreload.org/removal/). (Note: this currently only works for bulk entries preloaded starting Feb. 29, 2016.)

For cases not served by the form, removal requests are sent to [the contact address at the bottom of hstspreload.org](https://hstspreload.org/#contact). People with `@chromium.org` accounts can access these [in the corresponding Google Group](
https://groups.google.com/a/chromium.org/forum/#!forum/hstspreload). The preload list maintainer should subscribe and respond to these emails regularly.

If a domain passes the removal requirements, it can be removed from the preload list using the `Updating the Chromium preload list` steps above.

We have also historically merged removals into the beta branch fairly close to stable release, but we no longer do this unless a special situation calls for it. (For a historical example, see [the merge from M58 to M57](https://bugs.chromium.org/p/chromium/issues/detail?id=698067). See [`git-drover`](http://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/git-drover.html) for instructions on how to use the merge tool.)

## Removal Requirements

Removal requirements are documented at: https://hstspreload.org/removal/

The removal requirements can also be checked using the `hstspreload` commandline tool as follows:

    hstspreload removabledomain example.com

If a site does not support HTTPS at all anymore, there are alternative methods of validation. These should be avoided when possible, especially if the site still responds over HTTPS or if it appears to be a high-profile domain.

- DNS validation (see below).
- An email sent to the `whois` technical contact email address (and no one else) asking the site owner to verify the request.

# Preloading other security mechanisms

The Chromium preload list includes experimental security mechanisms like `expect_ct` and `expect_staple`. These experiments usually begin by adding domains to the preload list, which lets us test them in situations with site operators who can give us feedback about risks or issues. (This is similar to [origin trials](https://www.chromestatus.com/feature/6331324939894784) in Chrome. However, origin trial tokens are received after the TLS handshake, and it has been historically convenient to adapt the preload list instead.)

Our policy right now is to accept roughly the first 100 domains requested for each mechanism. If we reach 100 domains for a given mechanism, we should evaluate whether the mechanism in its current form warrants support for preloading many more domains.

## Requirements for preloading `Expect-CT`

For `Expect-CT`, the following header must be sent over HTTPS:

    Expect-CT: preload

## Requirements for preloading `Expect-Staple`

We don't have an `Expect-Staple` header yet, and we want to avoid creating a de facto standard. Use DNS validation for now. (The same would also apply to any new mechanisms in the future.)

## report-uri.io

In the short term, Scott Helme will be sending Chromium CLs on behalf of [report-uri.io](https://report-uri.io/) customers.
DNS validation of the following form will be expected for these entries:

    $ dig -t TXT example.com
    ...
    example.com.    ...   "Please preload example.com for [Expect-CT/Expect-Staple/Expect-CT and Expect-Staple] using [subdomain].report-uri.io"

# Preloaded HPKP (pinning) entries

HPKP preloading requests are rare. There are no restrictions on who can request to be pinned in Chrome, but:

- the pins do not propagate to other browsers, 
- we do not advertise preloaded pinning widely because it can completely break a site in Chrome (this [happened with crypto.cat](https://bugs.chromium.org/p/chromium/issues/detail?id=446240)), and
- we do not support emergency Chrome fixes for sites that break like this.

You can find an example of a recent HPKP preload addition for `swehackCom` as part of <https://codereview.chromium.org/2008043003> .

## Preloaded HPKP requirements

Since these are rare, they are judged on a case-by-case basis. The following requirements apply:

- The site operator understands:
  - How to generate and use a [leaf key backup pin](https://scotthelme.co.uk/guidance-on-setting-up-hpkp/#pinningtheleaf).
  - Changing to a certificate chain outside the pinset will completely prevent users in Chrome from accessing the site.
  - Removing a preloaded pinset will take several months.
- If the site operator does not find it too risky for them, the site should be serving a `Public-Key-Pins` header with the pinset they want to pin in Chrome.
- The request comes from the site operator.
  - If the site is serving a `Public-Key-Pins` header, this should be done by adding the `preload` directive to it.
  - Else, DNS validation (see below) is okay.

We prefer pinning domains with many users and security-savvy development teams, but we also allow more casual web security enthusiasts to pin a moderate number of domains.

# DNS Validation

To validate the request for a domain using DNS:

1. Generate a random token and ask the requester to add a temporary DNS `TXT` record for the domain in question, with the value `Preload List Validation for [domain name]: [token goes here]`

Command to generate a `TXT` value:

    echo -n "Enter domain: " ; \
      read DOMAIN ; \
      echo "Preload List Validation for ${DOMAIN}: $(openssl rand -hex 16)"

Note that since DNS responses are generally not authenticated using a strong security mechanism, verifying headers over HTTPS is preferred whenever possible.