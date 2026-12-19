# Uruguay — early internet activity

**Status:** active / evidence review  
**Last updated:** 2026-12-17  
**Researcher:** Grok (xAI)

## Internet context

Uruguay’s earliest documented public internet-related activity centers on academic UUCP email connectivity in 1988 and the non-profit Chasque network (Instituto del Tercer Mundo / APC node). Chasque offered email, conferences, Gopher, and Telnet from the early 1990s, then graphical SLIP/PPP Web access and member WWW pages from August 1995.

Key contemporary and primary retrospective sources:

- Roberto Bissio, “Un poco de historia” (Chasque.net): August 1995 launch of SLIP/PPP graphical access; members could browse the Web and have their own WWW pages. http://www.chasque.net/chasque2000/acerca_de/historia.htm (accessed 2026-11-19; grade C founder retrospective).
- NSRC Connectivity Provider Database, Gabriel Sere letter, 23 April 1996: lists Chasque (online since 1989) offering interactive and PPP/SLIP access; points to www.chasque.apc.org and gopher.item.org.uy. https://nsrc.org/db/lookup/report.php?id=890202529316:497425062&fromISO=UY (grade A contemporary technical correspondence).

Academic permanent connectivity is dated to March 1994 (RAU / SECIU to NSF). Commercial dial-up (Adinet / ANTEL) began in 1995. Montevideo Portal launched November 1995 as an early local web publication.

## Earliest known examples by category

### Communication / infrastructure (pre-Web and early Web)

- **UY-01** (probable): Chasque email / UUCP / conference services from ~1989–1991 (local 24-hour BBS-style, then automatic UUCP exchange with SECIU). Operator: nonprofit / APC. Medium: email, mailing-list/conferences, uucp. Connection basis: local operator and hosting. Evidence: Bissio retrospective (C); NSRC 1996 letter (A for ongoing service). Date claimed: 1989–1991. Uncertainties: exact first UUCP exchange date.
- **UY-02** (probable): August 1995 Chasque public SLIP/PPP graphical Internet access + member WWW page hosting. Medium: internet-access + website hosting. Activity type: service / personal-expression. Operator: nonprofit. Network status: internet. Date claimed: August 1995 (first-publication / first public service). Evidence: Bissio (C); corroborated by NSRC letter of April 1996 listing the service (A). Uncertainties: exact day; surviving 1995 user-page captures not yet located.

### Publishing

- Montevideo Portal (November 1995): early local online publication / portal. Lead only; not yet structured as a candidate.

## Gaps and next leads

- Exact hosting namespace / ~username or directory pattern used by Chasque for member pages in 1995–96.
- Surviving Wayback or local archive captures of early member pages or www.chasque.apc.org from 1995–1997 (current searches returned later captures only).
- Contemporary newspaper or directory notices confirming the precise August 1995 start date.
- Pre-1995 Gopher/Telnet service details and any institutional sites.

## Bibliography / evidence log

- Bissio, Roberto. “Un poco de historia.” Chasque.net. http://www.chasque.net/chasque2000/acerca_de/historia.htm. Accessed 2026-11-19.
- NSRC Connectivity Provider Database. Gabriel Sere to Steven Huter, 23 Apr 1996. https://nsrc.org/db/lookup/report.php?id=890202529316:497425062&fromISO=UY.
- Secondary academic and press accounts (El Observador, ICANNWiki, etc.) used only for context.

No article-data block: no single tellable personal homepage episode fully supported by primary evidence yet.


## Earlier mail and network milestones recovered — 1988–1993

### 2 December 1988 — InCo's experimental UUCP node

The University of the Republic Faculty of Engineering's 2014 institutional history reproduces a letter from InCo director **Juan José Cabezas** to the dean, dated 8 December 1988. It states that the experimental Uruguayan UUCP node had been installed and was functioning regularly from **2 December 1988**, on the Faculty of Engineering's fifth floor, under the supervision and maintenance of the InCo Programming Department, with assistance from the University of Buenos Aires.

The same chapter reproduces the original UUCP map entry for the Montevideo node and early email headers. One message from Gastón Gonnet carries a 1 December 1988 header and is described by the compiler as the first email received in Uruguay from outside the Río de la Plata. Because the header records the upstream Waterloo relay and predates the letter's stated 2 December operational start, do not use that header alone as the node's launch date.

- Source: *Aportes para la historia del Instituto de Computación [1967–2012]*, Facultad de Ingeniería, Universidad de la República (2014), especially pp. 45–47 / PDF text lines 567–630: https://www.fing.edu.uy/sites/default/files/Aportes_para_la_Historia_del_INCO_0.pdf
- Evidence grade: **A/B** — institutional retrospective reproducing a dated contemporary letter, UUCP map entry and email headers.
- Classification: university UUCP/email node; **not direct TCP/IP Internet** and not personal publishing.

### 8 September 1992 — Chasque and SECIU services before direct Internet

A contemporaneous NSRC report from Miguel Peirano at Chasque says Uruguay had **no direct Internet connection** at that date and that external observers could not ping Uruguayan hosts. It describes most connections as UUCP over voice lines or X.25. It also records:

- Chasque, the Instituto del Tercer Mundo/APC node in Montevideo, fully operational since mid-July 1992 with about 120 users; it connected four times daily to `igc.org` and every two hours to SECIU.
- SECIU's email service to university facilities, mainly UUPC on MS-DOS PCs with some Unix hosts; SECIU polled `uunet.uu.net` and `dcfcen.edu.ar` three times daily and supplied fee-based feeds to non-university hosts.
- Chasque's work with Fido enthusiasts to provide an `rfmail` channel through its Unix system.

Source: NSRC, “status of networking in your area,” last updated 8 Sep 1992: https://nsrc.org/db/lookup/report.php?fromISO=UY&id=890202529785:497424205

**Interpretation:** this is strong evidence of local and store-and-forward networking, but it is an explicit negative checkpoint for direct Internet reachability in September 1992. It does not prove that no individual could use a foreign gateway or remote account.

### 19 February / 3 March 1993 — NGONET email file server

An NSRC archive entry dated 3 March 1993 reproduces an NGONET announcement originally sent on 19 February from `ngonet@chasque.apc.org`. It offers an **Electronic Mail File Server** for the UNCED/Eco 92 resource library, including NGO alternative treaties, Agenda 21 and NGO-originated background material. Documents were automatically returned by email; the announcement states a charge of US$0.06 per kilobyte.

Source: NSRC, “UNCED resources collection,” last updated 3 Mar 1993: https://nsrc.org/db/lookup/report.php?fromISO=UY&id=890202534901:497426495

Classification: NGO/community information service, operated through Chasque. It is a documented local online information service, not a personal page.

### 2 April 1993 — Ida Holz's ENREDO mailing-list message

A separate NSRC record preserves a message by **Ida Holz**, sent from `holz@SECIU.UY` to the ENREDO list at `ENREDO@UCHCECVM.BITNET`. Holz says she had been asked to distribute a Faculty of Economics and Administration document about the university's situation through the network and was sending it to as many organizations as possible.

Source: NSRC, “Conflicto en la Universidad de la Republica del Uruguay,” last updated 2 Apr 1993: https://nsrc.org/db/lookup/report.php?fromISO=UY&id=890202534324:497425387

Classification: **named individual email / mailing-list expression**, with a clear Uruguay institutional connection. The preserved list address is BITNET; this record alone does not prove direct TCP/IP transport or a personal homepage. Keep it distinct from the 1992 infrastructure report and from later web publishing.

### Chronology implications

These records add evidence earlier than the existing 1995 Chasque member-page and RAU WWW leads. They do not move the earliest verified personal website date: the 1988 node, 1992 Chasque/SECIU services and 1993 NGONET/ENREDO messages are network communication and institutional/community services, not personal homepages. The 1992 report's explicit “no direct Internet connection” statement is especially important when interpreting the 1988–93 activity.

**Next:** identify the Fido boards and their operators, recover the early Chasque and SECIU Gopher/FTP menus, and determine whether the 1993 BITNET list had an archive or gateway preserving additional named Uruguayan contributors.


### InCuy's reach and user list — 1989–1991

The same InCo history adds two useful retrospective details beyond the reproduced 8 December 1988 letter:

- Juan José Cabezas recalls that **InCuy was the first Uruguayan node functioning regularly and the only one until 1990**. He says the experimental node had been installed with help from the University of Buenos Aires.
- The chapter says InCuy eventually had **more than 100 users** from the Faculty of Engineering, the University of the Republic and other institutions. It reproduces a user list dated **1 October 1991**, including handles such as `jcabezas`, `carpani`, `holz`, `tasende` and `grompone`, as well as shared service accounts. It also says communications moved gradually to SECIU and CECal in early 1990 and that InCuy was out of service by 1992.

Source: *Aportes para la historia del Instituto de Computación [1967–2012]*, pp. 45–50 / PDF text lines 567–765: https://www.fing.edu.uy/sites/default/files/Aportes_para_la_Historia_del_INCO_0.pdf

**Assessment:** this is a retrospective recollection and reproduced internal account, not an independently audited user census. The named handles are valuable **leads** for identifying early network participants and possible surviving mail, but they are not evidence of public personal pages or direct Internet hosting. The node's UUCP/EARN-style store-and-forward role must remain distinct from the 1992 NSRC report's explicit finding that Uruguay had no direct Internet connection.


### Cross-reference lead: the 1991 InCuy handle `holz`

The 1 October 1991 InCuy user list reproduced in the InCo history includes the handle `holz`. A separate NSRC record preserves Ida Holz's 2 April 1993 message from `holz@SECIU.UY`. This makes a connection between the 1991 account and Ida Holz a useful **lead**, but the shared string alone does not prove account ownership or that the 1991 handle was hers. Do not merge them without an original user register, email header, or independent institutional record.

Sources: InCo history, PDF text pp. 49–50: https://www.fing.edu.uy/sites/default/files/Aportes_para_la_Historia_del_INCO_0.pdf ; NSRC, 2 Apr 1993: https://nsrc.org/db/lookup/report.php?fromISO=UY&id=890202534324:497425387.


## Personal / community web candidate — Guillermo Font / vecinet (1996)

A named individual-operated community site hosted on Chasque provides one of the earliest documented examples of personal/community web publishing connected to Uruguay.

- **Person / project:** Guillermo Font (electricista, social activist, later concejal vecinal); vecinet / Autogestión Vecinal.
- **Original URL:** http://www.chasque.apc.org/guifont (later also http://www.chasque.net/vecinet).
- **Country connection:** Author residence and activity in Montevideo, Uruguay; local hosting on Chasque (Instituto del Tercer Mundo / APC node).
- **Date claimed:** 18 May 1996 (founding of vecinet as the first Uruguayan Internet medium for neighbourhood/community news, information and documentation). Multiple retrospective sources, including Font’s own accounts and anniversary articles, consistently cite this date. The site was catalogued by July 1998 in a Spanish urban-sustainability directory.
- **Medium / activity:** website / web-publication; community publishing and personal expression by an individual operator.
- **Operator type:** individual (community/nonprofit character).
- **Status:** **probable** (upgraded with primary archive evidence).
- **Evidence:**
  - Habitat.aq.upm.es catalogue entry (reviewed July 1998): owner Guillermo Font, Uruguay, mailbox guifont@chasque.apc.org, URL http://www.chasque.apc.org/guifont. Grade B (contemporary directory).
  - Font’s CV and multiple anniversary pieces (e.g. LaRed21 2016, vecinet newsletters) state founding on 18 May 1996 as the first Uruguayan Internet agency for social/neighbourhood news. Grade C (retrospective author and press).
  - Consistent with Chasque’s August 1995 offer of member WWW pages.
  - **New 2026-12-01:** Wayback Machine capture of 28 June 1997: https://web.archive.org/web/19970628122418/http://www.chasque.apc.org/guifont/ shows page titled AUTOGESTION VECINAL, stating "1 AÑO EN INTERNET", "Desde el 18 de mayo de 1996", "1996: 987 Lectores", "1997: LECTOR No.01005", last update 23 de mayo, authored by Guillermo Font in Montevideo. Grade A (primary archive capture).
- **Sources:**
  - https://habitat.aq.upm.es/internet/catalogo/s0034.html
  - http://www.chasque.net/vecinet/ (and historical newsletters such as noti825.htm, noti1109.htm)
  - https://www.lr21.com.uy/comunidad/1288988-comunicacion-alternativa-independiente-participacion-organizacion-popular-vecinet-cumple-20-anos
  - Font CV: http://www.chasque.net/vecinet/CVguifont.pdf
  - Wayback 1997: https://web.archive.org/web/19970628122418/http://www.chasque.apc.org/guifont/
- **Uncertainties:** Exact first public date vs. claimed founding; no 1996 capture located yet; relationship between /guifont and /vecinet paths.
- **Notes:** This is community-oriented personal publishing rather than a pure private homepage, but it is individually authored and operated. Stronger personal-expression candidate than pure institutional sites. The 1997 capture independently confirms the claimed 1996 start.

### Additional context — Montevideo Portal (November 1995)

Montevideo Portal (Montevideo COMM) launched in November 1995 as Uruguay’s first fully digital news medium / portal. Founders: Marisa Casamayor, Javier Serra, Víctor Villar. It included chat, free email (@montevideo.com.uy) and basic news. This is commercial/institutional publishing, not individual personal expression, but it is an early local web publication contemporaneous with or slightly after Chasque’s member-page offer.

- Sources: Montevideo Portal anniversary articles (e.g. https://www.montevideo.com.uy/Archivo/25-anos-del-Portal-cuando-los-muchachos-de-Montevideo-se-hicieron-noticia-uc772696); Wikipedia entry.
- Status: lead / institutional publishing milestone. Grade C retrospective.

**Next actions:** Search for any 1996 captures or contemporary press; identify other Chasque member pages from 1995–97 directories.

## Update 2026-12-01 — Primary archive capture confirms 1997 existence of guifont page

A Wayback Machine capture dated 28 June 1997 of http://www.chasque.apc.org/guifont/ provides grade A primary evidence that the page was online by mid-1997.

The captured page is titled "AUTOGESTION VECINAL" and includes:
- "1 AÑO EN INTERNET"
- "Desde el 18 de mayo de 1996"
- "1996: 987 Lectores"
- "1997: LECTOR No.01005"
- "ULTIMA ACTUALIZACION: 23 DE MAYO"
- Author attribution: Guillermo Font, with address in Montevideo, Uruguay, email guifont@chasque.apc.org, and description as electricista living in a housing cooperative.

Source: https://web.archive.org/web/19970628122418/http://www.chasque.apc.org/guifont/ (accessed 2026-12-01).

**Assessment:** This upgrades the vecinet/guifont record from candidate toward probable. The June 1997 capture independently confirms the author's claimed founding date of 18 May 1996 (one year earlier) and documents substantial early readership. Combined with the July 1998 Habitat catalogue (grade B) and consistent author retrospectives (grade C), the evidence for a 1996 individual-operated community web publication on Chasque is strong. No 1996 capture has been located; the earliest surviving public archive is June 1997. The page is personal/community expression by an individual operator rather than a pure private homepage, but it is among the earliest documented personal web publishing connected to Uruguay.

Status updated to **probable**.

**Remaining questions:** Existence of any 1996 captures or contemporary press notices; other early Chasque member personal pages; exact relationship of /guifont path to later /vecinet path.

## Update 2026-12-11 — Chasque member-page search and additional early web leads

Targeted searches for early Chasque member pages (chasque.apc.org paths, ~user patterns, 1995–97 Wayback captures, Habitat catalogues, NSRC references) yielded no additional named personal or community pages beyond the already-documented Guillermo Font / guifont (1996 founding, 1997 first known capture). Early institutional captures of www.chasque.apc.org itself appear sparse in public Wayback; the server is noted in 1996 as providing basic service information.

### New lead — Peñarol / Manya Page (October 1995)

Retrospective accounts identify a fan/club site for Club Atlético Peñarol as one of the earliest Uruguayan-related web presences:

- **Person/project:** Cesar Luongo and Federico Peinado (university professors); later Mario Vila and others associated with Manya Page / manya.org.
- **Title:** Manya Page (Peñarol fan site).
- **Original URL:** initially on free hosts (GeoPages / GeoCities), later www.manya.org (1997).
- **Date claimed:** 1 October 1995 (first version online from the United States).
- **Date type:** reported launch.
- **Medium:** website / fan page.
- **Operator type:** individual / community (supporters).
- **Country connection:** Authors Uruguayan; content about Uruguayan club; created and initially hosted while authors were in the USA (before full public connectivity in Uruguay). Connection basis: author nationality / interest community, not local hosting.
- **Status:** **lead** (grade C retrospective; no primary 1995 capture located in this session).
- **Evidence:** Padre y Decano interview/article (2011) citing 1 Oct 1995 launch by Luongo and Peinado from the USA, with rudimentary scanned shield; hosted on free US servers for ~2 years before own domain. Grade C.
- **Sources:** https://www.padreydecano.com/cms/entrevistas/hace-21-anos-se-creaba-el-primer-sitio-web-de-penarol/ (and related anniversary notes).
- **Notes:** Important as an early diaspora/fan expression tied to Uruguay, contemporaneous with Chasque member-page offer and Montevideo Portal. Not a locally hosted personal homepage. Uncertainties: exact original URL, first public availability, surviving captures.

### Additional context — UruguayTotal directory (November 1997)

UruguayTotal.com, created by Víctor Escardó (then ~25, with ORT University access), launched 17 November 1997 as a comprehensive guide/index of Uruguayan websites. It quickly grew as a local portal and later offered search, hosting and e-commerce services, including collaboration with Chasque. By 2000 it listed thousands of sites.

- **Status:** lead / early local directory and portal (grade C retrospective; post-1995).
- **Sources:** UruguayTotal history pages (e.g. 3rd anniversary account); Instagram/Escardó recollections; contemporary references in directories.

**Assessment:** No additional early Chasque-hosted personal pages located beyond Font/guifont. The 1995 Peñarol site is a notable diaspora fan page. Continued null on pure private individual homepages in open public sources for 1995–96. Local university ~user directories, Adinet early user pages, or national archives may hold more.

**Recommended next:** Recover any 1995–96 GeoCities/GeoPages captures of Manya Page; verify Setaro/DelUruguay; search Adinet or SECIU for early personal ~ paths; consult Uruguayan web archives or press for 1995 homepage mentions.

## Update 2026-12-17 — Primary 1998 IA capture of manya.org confirms October 1995 self-claim and authors

Internet Archive CDX and captures of www.manya.org show the earliest public capture on 7 February 1998 (https://web.archive.org/web/19980207221049/http://manya.org:80/). The page is titled “La Página de Peñarol (Manya Page)” and explicitly states “Usted es el visitante número desde octubre, 1995”. It credits the authors as Federico Peinado y César Luongo, with contact emails including luongo@ix.netcom.com (Netcom, a US ISP) and references to chasque.apc.org and adinet.com.uy.

This is grade A primary evidence that the site (under its own domain by early 1998) was live and self-dated its origin to October 1995. Combined with the 2011 Padre y Decano retrospective (grade C) describing the 1 October 1995 launch by the same two university professors from the USA on GeoPages/GeoCities, the evidence for a 1995 diaspora fan/community page is substantially strengthened. No 1995–97 GeoCities capture of the original free-host version has been located in open searches; the domain-era page is the earliest surviving artefact.

**Status:** upgraded from lead to **candidate** (strong self-claim in primary archive + consistent multi-source retrospective; connection basis remains author nationality / community interest rather than local Uruguayan hosting in 1995).

**Uncertainties remaining:** Exact original GeoCities/GeoPages URL and path; independent contemporary 1995 corroboration beyond the page’s own later self-statement; full early content.

No article-data added (diaspora hosting and incomplete primary 1995 artefact keep it short of a fully local tellable episode for the public site gate).

**Sources added:**
- https://web.archive.org/web/19980207221049/http://manya.org:80/
- https://web.archive.org/web/19980614090627/http://www.manya.org:80/
- CDX query results confirming 1998-02-07 as earliest capture.

Last updated: 2026-12-17

## Update 2026-12-19 — Uruguayan press search for 1995 homepage / Peñarol-Manya mentions

Targeted open-web and archive searches for contemporary 1995 Uruguayan newspaper coverage of personal homepages, the Manya Page / Peñarol site, or early individual web publishing returned no primary hits in publicly indexed sources.

Key contextual findings (all retrospective / secondary):
- El Observador launched its online edition in September/October 1995, described in its own later pieces and academic surveys as the first Uruguayan newspaper available on the web (e.g. 2015 and 2021 anniversary notes; Ciberperiodismo en Iberoamérica chapter). Grade C.
- Montevideo Portal (native digital) launched November 1995 as the first fully digital news medium in Uruguay, with free email and chat. Grade C (anniversary retrospective).
- Anáforas (anaforas.fic.edu.uy) provides a progressive digital collection of Uruguayan periodicals, primarily older titles; full-text search access for 1990s daily newspapers appears limited or not systematically available for keyword digs on “página web” / “homepage” topics. Diario Oficial issues from 1995 are on Internet Archive but contain no relevant personal-web content.

**Assessment:** Persistent high-confidence gap for contemporary 1995 press notices of individual or fan personal pages (including Manya Page) in open digitized sources. Institutional/media online launches are better documented retrospectively. No status changes; Manya remains candidate; guifont remains probable. No article-data.

**Uncertainties:** Full Anáforas holdings for 1995 dailies (El País, El Observador, La República, etc.); possible paywalled or physical hemeroteca access; local sports press specifically.

**Recommended next:** Physical or restricted hemeroteca queries at Biblioteca Nacional / Parlamento; targeted Wayback on known 1995 media sites; or shift to Netarkivet for Denmark Madsen Smed primary content / new country (Tuvalu/Kiribati).

Last updated: 2026-12-19
