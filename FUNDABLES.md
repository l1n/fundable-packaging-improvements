# Packaging improvements that could be funded

This page lists specific things that

1.  the Python packaging community wants
2.  are fairly well-scoped
3.  would happen much faster if the [Packaging Working
    Group](https://wiki.python.org/psf/PackagingWG) got funding to achieve them
    (through [donations](http://donate.pypi.org/) or grants/directed gifts)

Please contact the Packaging WG by emailing
[`packaging-wg@python.org`](mailto:packaging-wg@python.org) to ask us to estimate how much one of
these improvements would cost; we'll get back to you within a few business
days.

This is roughly prioritized by urgency and impact, but is not a roadmap.

## Foundational tool improvements

### Better specifications, toolchain, and services for building distributions

PyTorch, TensorFlow, and many other Python packages (especially
science packages) suffer from cross-platform installability problems,
which affect both users and developers. Packagers and users prefer using
built distributions (usually in the wheel format); publishing built
distributions increases convenience for end users because source code is
pre-compiled, which significantly reduces install time (e.g., from 10+
minutes to several seconds).

We'd like help to:

-   [Create a generic wheel-building
    service](https://github.com/pypa/packaging-problems/issues/25)  to make
    releases faster and more robust

We need funding for specification research and writing, backend and
frontend development, testing, DevOps/infrastructure/platform services,
user experience work, technical writing for end users, project
management, and community outreach.

#### Port auditwheel to Windows and Mac

The packaging tool [auditwheel](https://github.com/pypa/auditwheel)
"is a command line tool to facilitate the creation of Python wheel
packages for Linux (containing pre-compiled binary extensions) that
are compatible with a wide variety of Linux distributions" and key
standards. It can inspect a wheel, checking whether it is
standards-compliant. It can also repair a wheel. If a wheel depends on
libraries that are not on the system, it can rewrite that wheel and inject
libraries needed, parsing and rewriting ELF data. It can also repair the
relevant `manylinux` tag(s) on a wheel.

However, no such utility exists on Windows, and so package maintainers
on Windows face trouble creating wheels and debugging their
packages. And [the similar utility for Mac
OS](https://pypi.org/project/delocate/) does not share auditwheel's
code and user interface.

Since this was originally written, [delvewheel](https://github.com/adrien-delessert/delvewheel) has appeared as a Windows equivalent, and
[cibuildwheel](https://github.com/pypa/cibuildwheel) orchestrates the
correct platform-specific tool automatically. But the three tools
(auditwheel, delocate, delvewheel) remain separate codebases with
different interfaces. [Developers would still like to add Windows and Mac support to
auditwheel.](https://discuss.python.org/t/need-auditwheel-like-utility-for-other-platforms/2028/4)

We need funding for backend development, hardware, testing, continuous
integration platform services, technical writing for end users,
project management, and community outreach.

### Robust interoperability testing

We need funding to ensure core packaging tools work well with each other;
currently they aren't seamlessly interoperable. See [the integration-test
project](https://github.com/pypa/integration-test). This will help us get
faster at testing and rolling out bugfixes and features for **all** [Python
packaging and distribution tools](https://packaging.python.org/key_projects):
well-known projects like `pip`, `virtualenv`, and `wheel`, but also all the
downstream projects that depend on them.

### Revamp PyPI API

The [Python Package Index](https://pypi.org/), a key platform for Python developers, has a browser interface, but most people use PyPI by hitting its [API endpoints](https://warehouse.readthedocs.io/api-reference/#available-apis) with client applications such as `pip`. PyPI has [a minimal download API](https://warehouse.readthedocs.io/api-reference/) that does not implement [many features that users have requested](https://github.com/pypa/warehouse/labels/APIs%2Ffeeds).

Some progress has been made: [PEP 691](https://peps.python.org/pep-0691/) added a JSON serialization of the Simple Repository API, [PEP 700](https://peps.python.org/pep-0700/) added core metadata fields, and the legacy XML-RPC API has been progressively deprecated. But the lack of a full-featured download API in Warehouse still blocks improvements including:

-   [RSS feeds](https://github.com/pypa/warehouse/pull/7013) that
    other platforms could reuse to get PyPI updates in user tooling
-   [Security notification feeds](https://github.com/pypa/warehouse/issues/798)
-   [Caching for the bandersnatch mirroring
    client](https://github.com/pypa/warehouse/issues/284)

We'd like to [architect and implement a new Warehouse download API](https://github.com/pypa/warehouse/issues/284) to support these features, and deprecate and decommission the old endpoints. This requires backend development work, technical writing, user experience research, and publicity and coordination work within Python's community.

### De-duplicate and reorganize setuptools documentation

The [documentation for setuptools](https://setuptools.pypa.io/en/latest/)
has been partially reorganized since `distutils` was removed from the
standard library in Python 3.12 -- it now leads with `pyproject.toml`-based
configuration, and distutils-related content has been moved to a
[deprecated section](https://setuptools.pypa.io/en/latest/deprecated/distutils-legacy.html).
But there is still room for further de-duplication and navigation improvements.

We need funding for technical writer work and developer review.

### Add support for reproducible builds to setuptools

[Reproducible builds](https://en.wikipedia.org/wiki/Reproducible_builds) allow
developers to independently verify that a distributed software package was not
tampered with. Since a considerable number of the Python packages use
`setuptools`, adding support for reproducible builds to this build backend
can help to improve security in Python ecosystem as a whole.
Some preliminary works that can help structuring this activity are available (see
[pypa/setuptools#2133](https://github.com/pypa/setuptools/issues/2133),
[pypa/setuptools#1512](https://github.com/pypa/setuptools/pull/1512),
[pypa/setuptools#4290](https://github.com/pypa/setuptools/pull/4290), and
[pypa/wheel#362](https://github.com/pypa/wheel/issues/362)). Setuptools now
has partial support for `SOURCE_DATE_EPOCH`, but full bit-for-bit
reproducibility has not been achieved. Funding would be used to finalize the
development of this feature.

Remaining tasks are:
- Complete and verify `SOURCE_DATE_EPOCH` support for both sdists and wheels.
- Make both sdist and wheels independent of umask.
- Ensure that C/C++-extensions compiled with setuptools are reproducible.
- Document the process of verifying a sdist or wheel.

This project might require coordination with other tools in the ecosystem
(e.g. `wheel`).

### Audit and update package metadata

If we [audit and update PyPI metadata for existing projects based on
already-uploaded
artifacts](https://github.com/pypa/warehouse/issues/474#issuecomment-370986838),
we can publish information about what packages depend on each other and on
certain environments, and ensure a high-quality API for many tools to reuse and
build upon. The current PyPI upload API relies on the upload client extracting
the metadata and supplying it with the first upload request, and that isn't a
valid assumption for older upload clients. Currently, our constraint is a
combination of developer time, compute resources, and privileged backend
database access; funding would break this bottleneck.

### Improve user experience of packaging

User experience research, and UX and development implementation work, would [make
it easier for packagers to create configuration
files](https://github.com/pypa/packaging-problems/issues/1). We aim to use the
UX research work from [improvements in pip's user
experience](https://wiki.python.org/psf/Fundable%20Packaging%20Improvements#Improve_pip_user_experience)
and build on them to improve the larger experience of packaging for Python in
general.

### Package preview feature for PyPI

Right now, there are ways for package maintainers to test and share draft
versions of their upcoming releases, but they cause friction and confusion. So
we want to add [staged releases -- a temporary state that a release can be in,
where PyPI __has__ it and can evaluate it, but hasn't __published__ it
yet](https://github.com/pypa/warehouse/issues/726).

This will:

-   let project owners/maintainers
    preview/[test](https://github.com/pypa/warehouse/issues/720)
    how their package metadata displays on the website, and review where
    their fresh releases are out of compliance with site and
    interoperability requirements (preventing the problem of
    [maintainers wanting to re-upload removed files](https://github.com/pypa/packaging-problems/issues/74))
-   help cross-platform package maintainers
    [coordinate dozens of wheels built on multiple machines](https://github.com/pypa/warehouse/issues/4056) for simultaneous release
-   [Provide an interoperability check for toolchain developers, and a testing site for people learning packaging](https://github.com/pypa/warehouse/issues/2286)
-   [Simplify packagers' upload configuration files](https://github.com/takluyver/flit/issues/125)
-   reduce complexity that currently forces maintainers to use
    [confusing "dev" or prerelease version numbers](https://github.com/pypa/warehouse/issues/5707)
-   [Improve security of package uploads, by allowing maintainers to scope upload API tokens to the newly staged package](https://github.com/pypa/warehouse/issues/6378)
-   [Prevent package name conflicts](https://github.com/pypa/packaging-problems/issues/114)
-   [Streamline infrastructure maintenance and confusing documentation by letting us take down the separate test.pypi.org staging site](https://github.com/pypa/warehouse/issues/918)
-   Provide pre-release warnings to maintainers of packages that [fail metadata
    checks](https://github.com/pypa/packaging-problems/issues/264) (such as
    rejecting or warning for [packages without Python requirements
    metadata](https://github.com/pypa/warehouse/issues/3889), or [manylinux
    wheels that fail auditwheel
    checks](https://github.com/pypa/warehouse/issues/5420) -- as we increase
    the packaging ecology's strictness regarding metadata standards compliance,
    during the intermediate period where we're warning maintainers/owners about
    failing strictness checks but not yet blocking releases on those new
    stricter checks, the package preview feature will help us provide soft
    warnings.

We'll need database support for understanding the release state ("is
this published or not"), user experience and developer support, and
testing, security, infrastructure, and project management support.

### Feature flag system on PyPI

It's difficult to roll out new features gradually to PyPI's test site or
to selected test users. Warehouse now has an internal, admin-facing
feature flag system (used to gate the rollout of Trusted Publishers, 2FA
enforcement, and UI changes), but it is not exposed to end users. A fuller
[feature flag system](https://github.com/pypa/warehouse/issues/5869) would help us do targeted outreach to particular groups of
users, deploy more confidently, and roll back changes when needed. We'd
need user experience, front and backend engineer, data analytics, and
project management support to develop and deploy this.

### User support ticket system

Python packagers who need help currently create
[Sourceforge](https://sourceforge.net/p/pypi/support-requests/)
and [GitHub](https://github.com/pypa/pypi-support/issues) tickets,
email mailing lists, tweet at maintainers, and so on. PyPI now has a
[help and reporting system](https://pypi.org/help/) that supports
account recovery, project name requests, and malware/spam reporting
(the [malware reporting pipeline was improved in
2024](https://blog.pypi.org/posts/2024-03-07-malware-reporting-evolved/)).
But a fully
[unified user support ticket system](https://github.com/pypa/warehouse/issues/3231#issuecomment-405561741), integrated into Warehouse, would still:

-   [support username changes](https://github.com/pypa/warehouse/issues/1190)
-   provide a [transfer system for abandoned/unmaintained projects](https://github.com/pypa/warehouse/issues/1506)
-   reduce work for PyPI's core developers who currently have to sift
    through user support issues to find bug reports and feature requests
-   enable PyPI admins to better delegate support and moderation work to
    volunteers

We need funding for backend and frontend development, testing and
security checks, DevOps/infrastructure/platform services (including
API/email integration), user experience work, technical writing for end
users, project management, and community outreach.

### Architecture to support alternative authentication methods in packaging tools

Python packaging tools that interact with package indexes, such as pip ([pypa/pip#4475](https://github.com/pypa/pip/issues/4475)) and twine ([pypa/twine#362](https://github.com/pypa/twine/issues/362)), currently only have simple authentication support to secure private sources, such as [basic access authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). Open source tool maintainers acknowledge that, when using third-party indices, sometimes organisational policies require stronger authentication methods, such as single sign-on. [Trusted Publishers](https://docs.pypi.org/trusted-publishers/) now provides OIDC-based authentication for uploads to PyPI itself (see below), but pip and twine still lack pluggable authentication support for private package indexes. We believe it's beneficial to develop a pluggable Python library that can be depended by the packaging tools to provide additional authentication methods. But we lack both the use case and domain knowledge in the area. We are looking for funding and expertise support from organisations.

We are interested in developing a shared interface and implementation for various alternative authentication methods. Support can be developed for both tools (and maybe more), so organisations can choose to install them to be able to use e.g. Kerberos to secure their private package indexes. The work involved would include development, research, project management, and technical writing work towards the following tasks:

* Survey various authentication methods, and how they can be implemented as a pluggable library.
* Develop an interface that tools (e.g. pip) can implement to detect authentication method support, and call into the library that provides it.
* Develop and maintain libraries that implement the various auth methods for users to install when support is needed.

### Release wheel 1.0 and provide a public API

The wheel project, the official binary distribution format for Python,
is [approaching version
1.0](https://mail.python.org/archives/list/distutils-sig@python.org/thread/X2NNYA25EBAQYTPKRSJASPIBY6YT5VKB/) but remains in the 0.x series. The
[milestone](https://github.com/pypa/wheel/milestone/1) includes
[Provide a public API: "Since there is clearly a need for wheel to
function as a library as well, a public API should be defined and
documented."](https://github.com/pypa/wheel/issues/262) The stability
implied by the 1.x version number, and the public API, will improve
other tools' ability to call and reuse `wheel`, thus reducing
duplication and improving other toolmakers' ability to move faster and
maintain their codebases more easily. We would like support for design
and implementation, community coordination, and technical writing.

## Security improvements and prerequisites

### System to label projects on PyPI with administrative statuses/attributes

To scale up our anti-abuse moderation and help package maintainers with
security response, we need to be able to, for instance, mark a release
as deprecated or a project as unsupported. [PEP 592](https://peps.python.org/pep-0592/) added "yank" support, which has been
[live on PyPI since April 2020](https://github.com/pypi/warehouse/pull/5838),
but we still need a more generic system to mark projects as deprecated or
unmaintained. [PEP 753](https://peps.python.org/pep-0753/) has been drafted
to allow maintainers to set a lifecycle status for their project, but is not
yet accepted or implemented. We need support to finish the design and
implement this. (See
[notes from this meeting](https://wiki.python.org/psf/PackagingWG/2019-03-22-Warehouse).)

### Security notifications for vulnerable packages

To keep PyPI's users secure, we want to give them
[an opt-in communication channel to hear about security vulnerabilities for the packages they use](https://github.com/pypa/warehouse/issues/798). Implementing this would also give us
architectural support to __warn or prevent__ `pip` users who try to
install a PyPI package that's been found to be broken or malware.

Some progress has been made: [pip-audit](https://github.com/pypa/pip-audit)
allows users to check installed packages against the
[PyPI Advisory Database](https://github.com/pypa/advisory-database), and
PyPI has begun showing vulnerability banners on project pages. But a full
opt-in notification system integrated into PyPI has not yet been built. We
need funding for user experience work, development, testing,
infrastructure, potentially platform services (e.g., SMS), and community
outreach.

# Items that have now been funded or completed

Some TODOs that were on this page have now received funding or been completed!

## Foundational tool improvements

### Finish dependency resolver for pip

__([This was funded](https://pyfound.blogspot.com/2019/11/seeking-developers-for-paid-contract.html) and
[we hired people to work on this project](https://github.com/python/request-for/blob/master/2020-pip/RFP.md). The [new resolver shipped as the default in pip 20.3](https://blog.python.org/2020/11/pip-20-3-release-new-resolver.html) in November 2020. The old resolver was removed in pip 21.0.)__

### Improve pip user experience

__This was funded, thanks to
[the Chan Zuckerberg Initiative](https://chanzuckerberg.com/eoss/proposals/improving-user-experience-and-debuggability-of-pip-for-all-python-users/) and
[Mozilla Open Source Support](https://www.mozilla.org/en-US/moss/).__

### Implement metadata PEPs

__These are now implemented across the ecosystem.__

[PEP 643](https://peps.python.org/pep-0643/) (accepted November 2021) specifies
static metadata from source distributions. It is now supported in setuptools, flit-core,
and hatchling. [PEP 658](https://peps.python.org/pep-0658/) (accepted March 2022)
allows package indexes to serve distribution metadata without requiring a download of
the full distribution file. It [went live on PyPI in May
2023](https://discuss.python.org/t/pep-658-714-are-now-live-on-pypi/26693), and
pip 23.1+ uses it to speed up dependency resolution. [PEP
714](https://peps.python.org/pep-0714/) subsequently renamed the relevant
attribute for consistency.

### Make setuptools the reference implementation of the distutils API

__This is done.__ Per [PEP 632](https://peps.python.org/pep-0632/),
`distutils` was deprecated in Python 3.10 and [removed from the standard
library in Python 3.12](https://docs.python.org/3/whatsnew/3.12.html) (October
2023). Setuptools ships its own copy of `distutils` (under
`setuptools._distutils`) for backward compatibility.

### Improve specificity of license classifiers

__This is done.__ [PEP 639](https://peps.python.org/pep-0639/) reached Final
status, introducing `License-Expression` (using [SPDX
syntax](https://packaging.python.org/en/latest/specifications/license-expression/))
and `License-File` core metadata fields as part of Metadata 2.4. Implemented in
Hatch, with [support added to
setuptools](https://packaging.python.org/en/latest/guides/licensing-examples-and-user-scenarios/).

### Standardize and implement a lockfile format

__This is done.__ After [PEP 650](https://peps.python.org/pep-0650/) and [PEP
665](https://peps.python.org/pep-0665/) were rejected, [PEP
751](https://peps.python.org/pep-0751/) was [accepted in March
2025](https://snarky.ca/why-it-took-4-years-to-get-a-lock-files-specification/).
It establishes
[`pylock.toml`](https://packaging.python.org/en/latest/specifications/pylock-toml/)
as the standard lockfile format. PDM, uv, and pip have begun adding support.

## Security improvements

### Improved support for Multi-Factor Authentication in Warehouse (PyPI)

__This is done.__ 2FA was [required for critical projects starting in
2022](https://blog.pypi.org/posts/2023-05-25-securing-pypi-with-2fa/), extended
to all project maintainers through 2023, and [became mandatory for all PyPI
users on January 1, 2024](https://blog.pypi.org/posts/2023-12-13-2fa-enforcement/).

### Alternative authentication for PyPI uploads (Trusted Publishers)

__This is done.__ [Trusted
Publishers](https://blog.pypi.org/posts/2023-04-20-introducing-trusted-publishers/)
launched in April 2023, using OpenID Connect (OIDC) to allow CI/CD systems to
publish to PyPI without long-lived API tokens. Supports [GitHub
Actions](https://docs.pypi.org/trusted-publishers/using-a-publisher/), Google
Cloud Build, GitLab CI/CD, and ActiveState. Building on this, [PEP
740](https://peps.python.org/pep-0740/) added [Sigstore-based digital
attestations](https://blog.pypi.org/posts/2024-11-14-pypi-now-supports-digital-attestations/)
(live November 2024).

### Check for insecure maintainer email addresses

__This is done.__ As of [August
2025](https://blog.pypi.org/posts/2025-08-18-preventing-domain-resurrections/),
PyPI periodically checks for expired domains and unverifies affected email
addresses. Over 1,800 addresses have been unverified. Password resets are
blocked for unverified addresses.

### Productionize malware detection

__This has seen major progress.__ PyPI now has automatic typosquatting detection
at project creation, improved behavioral analysis, a structured [malware
reporting workflow](https://blog.pypi.org/posts/2024-03-07-malware-reporting-evolved/),
and hardened upload pipelines. Per [PyPI's 2025 Year in
Review](https://blog.pypi.org/posts/2025-12-31-pypi-2025-in-review/), 66% of
malware reports are handled within 4 hours.
