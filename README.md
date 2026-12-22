<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img src="assets/header-dark.svg" width="100%" alt="Hi! I'm Tommy. I'm building PeatGuard, contributing to Jenkins, SPDX and ZAP, and playing CTFs." />
</picture>

I study Computer Science at NUS. These days I'm building **PeatGuard** and contributing fixes to **open-source tools**, with some CTFs and pentesting on the side (OSCP+).

[LinkedIn](https://www.linkedin.com/in/tommyquak)

### <img src="assets/icons/globe.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; PeatGuard

<table>
<tr>
<td>
<p><b>Satellite radar</b> tools for village-led peatland restoration.</p>
<p>Behind it is an <b>InSAR pipeline on an HPC cluster</b> that has processed <b>93 ALOS-2 scenes</b> into <b>1,650 interferograms</b>, plus an operator web console.</p>
<p>🏆 <b>3 awards in 2026</b>, including <b>2nd of 44 teams</b> at the PDMA global finals (see Achievements)</p>
<p><a href="https://peatguard.com">peatguard.com</a> · <a href="https://github.com/tommyquak/peatguard">Public Showcase</a></p>
</td>
</tr>
</table>

### <img src="assets/icons/git-merge.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; OSS

<table>
<tr><th align="left">Project</th><th align="left">Highlight</th></tr>
<tr>
<td nowrap><img src="https://cdn.simpleicons.org/jenkins/4493f8" width="20" height="20" align="absmiddle" alt="" />&nbsp; <b><a href="https://github.com/jenkinsci/oic-auth-plugin">Jenkins</a></b><br><sub>OpenID Connect plugin and plugin modernizer</sub></td>
<td><b>6 merged PRs</b>: restored the <code>AvatarProperty</code> descriptor that went missing after OIDC login (<b>shipped in release 4.737</b>), fixed an empty clock skew default and the Google and GitLab JCasC examples that configuration-as-code rejected (<b>4.741</b>), and fixed two recipes in the plugin modernizer.</td>
</tr>
<tr>
<td nowrap><img src="https://cdn.simpleicons.org/spdx/4493f8" width="20" height="20" align="absmiddle" alt="" />&nbsp; <b><a href="https://github.com/spdx">SPDX</a></b><br><sub>Java libraries, tools-java and Maven plugin</sub></td>
<td><b>8 merged PRs</b>, mostly tightening SPDX validation: <b>absolute</b> document namespaces, document SPDX IDs in <b>JSON, YAML and XML</b>, <code>.ttl</code> support, and <b>valid SPDX 3</b> creation info from the Maven plugin. The plugin also <b>fails the build on an invalid SBOM</b> and keeps dependencies that sit under an excluded scope.</td>
</tr>
<tr>
<td nowrap><img src="assets/icons/shield-check.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; <b><a href="https://github.com/projectdiscovery/nuclei-templates">Nuclei</a></b><br><sub>Detection templates</sub></td>
<td><b>5 detection templates</b>: two GeoServer SSRFs (<b>CVE-2026-120701</b> and <b>CVE-2026-120706</b>), a reflected XSS in GeoServer's WMS GetFeatureInfo (<b>CVE-2025-21621</b>), a Keycloak redirect URI validation bypass (<b>CVE-2026-3872</b>) and unauthenticated flow enumeration in Kestra (<b>CVE-2026-123349</b>). <b>All merged into the official template library.</b></td>
</tr>
<tr>
<td nowrap><img src="https://cdn.simpleicons.org/zap/4493f8" width="20" height="20" align="absmiddle" alt="" />&nbsp; <b><a href="https://github.com/zaproxy/zap-extensions">ZAP</a></b><br><sub>Zed Attack Proxy scan rules</sub></td>
<td><b>2 merged PRs</b>: fixed false positives in the <code>Server</code> header scan rule, which reported names like <code>AmazonS3</code> as version leaks, and reserved ID 40050 for a <b>Java deserialization</b> active scan rule, now in review.</td>
</tr>
<tr>
<td nowrap><img src="assets/icons/tools.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; <b><a href="https://github.com/openrewrite/rewrite">OpenRewrite</a></b><br><sub>Automated Java refactoring</sub></td>
<td><b>2 merged PRs</b>, both <b>shipped in release 8.140.0</b>: <code>AddMethodParameter</code> no longer adds a parameter after varargs, which didn't compile, and <code>ReplaceConstant</code> now handles statically imported constants in local variables.</td>
</tr>
</table>

PRs in review at <b>Apache</b> (Maven Surefire, RAT), <b>TestNG</b>, <b>GeoTools</b>, <b>CycloneDX</b>, <b>Eclipse Otterdog</b>, <b>Artemis</b> and <b>pwntools</b> · <a href="https://github.com/search?q=author%3Atommyquak+is%3Apr+is%3Apublic+-user%3Atommyquak&type=pullrequests">All pull requests →</a>

### <img src="assets/icons/rocket.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; Also building

- **[Dry Season Waltz](https://github.com/tommyquak/GarugonsSpaceApps)**, NASA Space Apps 2026 **Global Nominee**. A web map of Borneo's peatlands through **NISAR's first dry season**, with fire detections on top. [Open the map](https://tommyquak.github.io/GarugonsSpaceApps/)
- **[KakiMETch](https://github.com/kakimetch/KakiMETch)**, a medical escort scheduling platform. **Selected for incubation** by GoodHub SEA at [The Good Hack 2026](https://luma.com/luvjt3nf), part of the Build for Good community by Open Government Products.

### <img src="assets/icons/trophy.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; Achievements

<table>
<tr><th align="left">Event</th><th align="left">Result</th></tr>
<tr><td><img src="assets/icons/trophy.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://www.pdma.org/page/student-innovation-challenge">PDMA Global Student Innovation Challenge 2026</a></td><td><b>2nd of 44 teams</b> at the global finals in Atlanta, USA (PeatGuard)</td></tr>
<tr><td><img src="assets/icons/trophy.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://cde.nus.edu.sg/event-detail/singapore-defense-tech-hackathon/">Singapore Defence Tech Hackathon 2026</a></td><td><b>2nd place</b>, LOTR track. Led a five-person team on a counter-drone C2 simulation (<a href="https://github.com/tommyquak/garudians-sdth-showcase">Public Showcase</a>)</td></tr>
<tr><td><img src="assets/icons/trophy.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://www.spaceappschallenge.org/">NASA International Space Apps Challenge 2026</a></td><td><b>Global Nominee</b> (<a href="https://github.com/tommyquak/GarugonsSpaceApps">Dry Season Waltz</a>)</td></tr>
<tr><td><img src="assets/icons/star.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://sustainability.stanford.edu/global-sustainability-challenge">Stanford EcoGlobal accelerator (2026 Cohort)</a></td><td><b>Inducted</b>, pitched to investors at Stanford University (PeatGuard)</td></tr>
<tr><td><img src="assets/icons/trophy.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://luma.com/9jwh2595">Hult Prize Singapore Finals 2026</a></td><td><b>2nd place</b> (PeatGuard)</td></tr>
<tr><td><img src="assets/icons/shield-check.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://www.csa.gov.sg/news-events/events/singapore-cyber-conquest-2026/">Singapore Cyber Conquest 2026</a></td><td><b>Top 8</b> in the national finals, <b>3rd</b> in online qualifiers</td></tr>
<tr><td><img src="assets/icons/shield-check.svg" width="16" height="16" align="absmiddle" alt="" />&nbsp; <a href="https://www.facebook.com/cellebritedigitalintelligence/posts/the-scores-are-tallied-and-were-proud-to-share-the-top-teams-and-individuals-of/1675052051304377/">Cellebrite CTF 2026</a></td><td><b>4th</b> of the top 5 individuals worldwide, Investigators track</td></tr>
</table>

### <img src="assets/icons/tools.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp; Tech Stack

<table>
<tr><th nowrap align="left">Languages</th><td><img src="https://cdn.simpleicons.org/python/4493f8" width="18" height="18" align="absmiddle" alt="" />&nbsp;Python &nbsp;&nbsp; <img src="https://cdn.simpleicons.org/openjdk/4493f8" width="18" height="18" align="absmiddle" alt="" />&nbsp;Java &nbsp;&nbsp; <img src="https://cdn.simpleicons.org/gnubash/4493f8" width="18" height="18" align="absmiddle" alt="" />&nbsp;Bash &nbsp;&nbsp; <img src="assets/icons/terminal.svg" width="18" height="18" align="absmiddle" alt="" />&nbsp;PowerShell</td></tr>
<tr><th nowrap align="left">Platforms</th><td><img src="https://cdn.simpleicons.org/linux/4493f8" width="18" height="18" align="absmiddle" alt="" />&nbsp;Linux &nbsp;&nbsp; <img src="https://cdn.simpleicons.org/docker/4493f8" width="18" height="18" align="absmiddle" alt="" />&nbsp;Docker</td></tr>
<tr><th nowrap align="left">Radar</th><td><img src="assets/icons/broadcast.svg" width="18" height="18" align="absmiddle" alt="" />&nbsp;ISCE2 &nbsp;&nbsp; <img src="assets/icons/graph.svg" width="18" height="18" align="absmiddle" alt="" />&nbsp;MintPy</td></tr>
</table>
