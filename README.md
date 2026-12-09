# John JEAN

Security researcher, founder of [Wargan](https://www.wargan.com), based in Paris. I audit source code and publish the results as detailed
advisories after coordinated disclosure with the maintainers.

Everything I publish lives on [johnjean.io](https://johnjean.io/). This account
exists to file vulnerability reports on GitHub and to send patches when I have
one. There is no proof of concept in any public repository: I send them to
maintainers on request, and only to them.

## Advisories

| Date | Project | Status | References |
|---|---|---|---|
| 2026-12 | [Syncthing <= 2.1.7: folder isolation bypass, data leak to any paired device](https://johnjean.io/advisories/syncthing-folder-isolation-bypass/) | fixed in 2.2.0 | [CVE-2026-147690](https://www.cve.org/CVERecord?id=CVE-2026-147690) |
| 2026-12 | [hitch and Varnish Enterprise SSL/TLS add-on <= 1.8.0: worker crash](https://johnjean.io/advisories/hitch-proxy-client-cert-worker-crash/) | fixed in 1.8.1 | CVE pending, [VV00003](https://docs.varnish-software.com/security/VV00003/) |
| 2026-11 | [authentik <= 2026.8.6: authentication bypass in nginx forward auth](https://johnjean.io/advisories/authentik-nginx-forward-auth-bypass/) | fixed in 2026.8.7 and 2026.5.9 | [GHSA-55mc-jpww-xm3p](https://github.com/goauthentik/authentik/security/advisories/GHSA-55mc-jpww-xm3p) |
| 2026-11 | [eLabFTW <= 6.0.11: full user directory disclosure to any team member](https://johnjean.io/advisories/elabftw-directory-exfiltration/) | fixed in 6.1.0 | CVE pending, [GHSA-qxg9-4cmh-xjgw](https://github.com/elabftw/elabftw/security/advisories/GHSA-qxg9-4cmh-xjgw), [GHSA-6xv4-h4g9-9vqc](https://github.com/elabftw/elabftw/security/advisories/GHSA-6xv4-h4g9-9vqc), [GHSA-9779-f2ph-2ff9](https://github.com/elabftw/elabftw/security/advisories/GHSA-9779-f2ph-2ff9) |
| 2026-11 | [weborf <= 1.7: unauthenticated remote code execution](https://johnjean.io/advisories/weborf-unauthenticated-remote-code-execution/) | fixed in 1.8 | [CVE-2026-142488](https://www.cve.org/CVERecord?id=CVE-2026-142488), [CVE-2026-142489](https://www.cve.org/CVERecord?id=CVE-2026-142489) |
| 2026-10 | [pound <= 4.23: unauthenticated remote DoS via Connection header parsing](https://johnjean.io/advisories/pound-unauthenticated-remote-dos/) | fixed in 4.24 | [CVE-2026-142692](https://www.cve.org/CVERecord?id=CVE-2026-142692) |
| 2026-10 | [chasquid <= 1.18.0: multiple unauthenticated remote DoS](https://johnjean.io/advisories/chasquid-unauthenticated-remote-dos/) | fixed in 1.19.0 | CVE pending, [GHSA-gxpq-7pw8-6jff](https://github.com/albertito/chasquid/security/advisories/GHSA-gxpq-7pw8-6jff), [GHSA-fpm2-hmv2-6j82](https://github.com/albertito/chasquid/security/advisories/GHSA-fpm2-hmv2-6j82) |
| 2026-10 | [Yellow <= 1.0.6: privilege escalation from editor to administrator](https://johnjean.io/advisories/yellow-editor-to-administrator-privilege-escalation/) | fixed in 1.0.7 | [CVE-2026-142098](https://www.cve.org/CVERecord?id=CVE-2026-142098) |
| 2023-04 | [Shoppingfeed <= 1.8.2: unauthenticated SQL injection in the product feed](https://johnjean.io/advisories/shoppingfeed-prestashop-sql-injection/) | fixed in 1.8.3 | [CVE-2023-28839](https://www.cve.org/CVERecord?id=CVE-2023-28839) |
| 2015-11 | [Amazon Pay SDK: payment notification forgery via unvalidated SigningCertURL](https://johnjean.io/advisories/amazon-api-cryptographic-verification/) | fixed in amzpayments (PrestaShop) | [APSA2016-01](https://web.archive.org/web/20170111161328/https://payments.amazon.com/help/202025050) |
| 2013-05 | [Invision Power Board <= 3.4.4: admin account takeover to code execution](https://johnjean.io/advisories/invision-power-board-admin-account-takeover/) | fixed by the vendor | [CVE-2013-3725](https://www.cve.org/CVERecord?id=CVE-2013-3725) |
| 2010-10 | [Facebook: XSS / CSRF worms on the social network](https://johnjean.io/advisories/facebook-xss-csrf-worms/) | fixed by Facebook | n/a |
| 2006-10 | [PunBB <= 1.2.13: multiple vulnerabilities](https://johnjean.io/advisories/punbb-multiple-vulnerabilities/) | fixed in 1.2.14 | [CVE-2006-5735](https://www.cve.org/CVERecord?id=CVE-2006-5735), [CVE-2006-5736](https://www.cve.org/CVERecord?id=CVE-2006-5736), [CVE-2006-5737](https://www.cve.org/CVERecord?id=CVE-2006-5737) |

Several more are in coordinated disclosure and will appear on the site when the
fixes are out. The [RSS feed](https://johnjean.io/feed.xml) carries every new
advisory.

## Contact

john@wargan.com, PGP `0xDC3CB82BF0967AF0`
(fingerprint `4572 9EA1 3CE5 C8B5 D2CF 0BD8 DC3C B82B F096 7AF0`, key on the
[Work with me](https://johnjean.io/work-with-me/) page).
