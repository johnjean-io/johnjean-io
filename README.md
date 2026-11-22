# John JEAN

Security researcher, group CTO, based in Paris. I audit source code and publish the results as detailed
advisories after coordinated disclosure with the maintainers.

Everything I publish lives on [johnjean.io](https://johnjean.io/). This account
exists to file vulnerability reports on GitHub and to send patches when I have
one. There is no proof of concept in any public repository: I send them to
maintainers on request, and only to them.

## Advisories

| Date | Project | Status | References |
|---|---|---|---|
| 2026-11 | [weborf <= 1.7: unauthenticated remote code execution](https://johnjean.io/advisories/weborf-unauthenticated-remote-code-execution/) | fixed in 1.8 | CVE pending |
| 2026-10 | [chasquid <= 1.18.0: multiple unauthenticated remote DoS](https://johnjean.io/advisories/chasquid-unauthenticated-remote-dos/) | fixed in 1.19.0 | CVE pending, [GHSA-gxpq-7pw8-6jff](https://github.com/albertito/chasquid/security/advisories/GHSA-gxpq-7pw8-6jff), [GHSA-fpm2-hmv2-6j82](https://github.com/albertito/chasquid/security/advisories/GHSA-fpm2-hmv2-6j82) |
| 2015-11 | [Amazon Pay SDK: payment notification forgery via unvalidated SigningCertURL](https://johnjean.io/advisories/amazon-api-cryptographic-verification/) | fixed in amzpayments (PrestaShop) | n/a |
| 2013-05 | [Invision Power Board <= 3.4.4: admin account takeover leading to code execution](https://johnjean.io/advisories/invision-power-board-admin-account-takeover/) | fixed by the vendor | [CVE-2013-3725](https://nvd.nist.gov/vuln/detail/CVE-2013-3725) |
| 2010-10 | [Facebook: XSS / CSRF worms on the social network](https://johnjean.io/advisories/facebook-xss-csrf-worms/) | fixed by Facebook | n/a |
| 2006-10 | [PunBB <= 1.2.13: multiple vulnerabilities](https://johnjean.io/advisories/punbb-multiple-vulnerabilities/) | fixed in 1.2.14 | [CVE-2006-5735](https://nvd.nist.gov/vuln/detail/CVE-2006-5735), [CVE-2006-5736](https://nvd.nist.gov/vuln/detail/CVE-2006-5736), [CVE-2006-5737](https://nvd.nist.gov/vuln/detail/CVE-2006-5737) |

Several more are in coordinated disclosure and will appear on the site when the
fixes are out. The [RSS feed](https://johnjean.io/feed.xml) carries advisories
and research.

## Contact

john@wargan.com, PGP `0xDC3CB82BF0967AF0`
(fingerprint `4572 9EA1 3CE5 C8B5 D2CF 0BD8 DC3C B82B F096 7AF0`, key on the
[Work with me](https://johnjean.io/work-with-me/) page).
