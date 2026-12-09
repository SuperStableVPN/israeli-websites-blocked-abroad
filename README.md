# Israeli websites that block access from abroad: 106 sites checked

A dataset of 106 Israeli websites (government, health funds, hospitals, banks, pension, municipalities, telecom, transport, army, education, shopping) and whether each one opens from outside Israel.

**Result of the check on 23 October 2026: 56 sites opened from abroad, 50 blocked access.**

The sites that block access from abroad include the Israel Tax Authority, the pension clearing house (HaMislaka HaPensionit), Clalit, Leumit, the patient portals of 13 of 15 hospitals, the five large municipalities, CityPay, HOT, Yes, Israel Post, the IDF personal area, Mashov, Shufersal and Yad2. Every bank and credit card login on the list opened.

- Data: [`data/2026-10-23.csv`](data/2026-10-23.csv)
- Archived copy with a DOI: [10.5281/zenodo.25027318](https://doi.org/10.5281/zenodo.25027318)
- Full write-up with the reasons behind each group: [Which Israeli Websites Block Access from Abroad](https://superstablevpn.ca/en/guides/israeli-sites-access-check/)

## Summary by category

| Category | Checked | Open | Blocked |
| --- | ---: | ---: | ---: |
| Government and tax | 9 | 8 | 1 |
| Courts, debts and property | 5 | 3 | 2 |
| Health funds | 4 | 2 | 2 |
| Hospitals | 15 | 2 | 13 |
| Banks and credit cards | 10 | 10 | 0 |
| Investments | 4 | 2 | 2 |
| Pension, insurance and payslips | 11 | 9 | 2 |
| Municipalities, water and gas | 13 | 2 | 11 |
| Telecom and TV | 10 | 6 | 4 |
| Transport | 6 | 3 | 3 |
| Army | 3 | 1 | 2 |
| Education | 8 | 4 | 4 |
| Shopping for family | 6 | 3 | 3 |
| Other | 2 | 1 | 1 |
| **Total** | **106** | **56** | **50** |

## How the check was done

- Each site was opened in an ordinary browser on a home internet connection in Canada.
- Where a service has a personal area, the login page was opened, not the home page.
- `open` means the login page loaded in full. Nobody logged in.
- Where a service has several addresses (a website and a personal area, for example) and even one of them did not load, the service is marked `blocked`.
- A `blocked` site typically keeps loading forever, shows an error page, stays blank, or says outright that it is not available from your region.

## Limits of this data

- It is a snapshot of one day from one country. From another country or another provider the picture may differ slightly.
- Israeli sites start blocking access from abroad during waves of cyberattacks and lift the blocks later, usually without notice. A site marked `open` can become `blocked` and the other way round.
- A site that opens may still not let you log in: one-time codes go to the phone number the service has on file, often an Israeli number.

## Columns

| Column | Meaning |
| --- | --- |
| `category` | Topic group |
| `service` | Name of the service and which part of it was opened |
| `urls` | Address or addresses checked, separated by ` ; ` |
| `status` | `open` or `blocked` |
| `checked_on` | Date of the check, ISO 8601 |
| `checked_from` | Country the check was made from, ISO 3166-1 alpha-2 |
| `guide` | A how-to page for the service, where one exists |

New checks will be added as new dated files in `data/`, so earlier snapshots stay available for comparison.

## Full list

### Government and tax

| Service | Address | From abroad |
| --- | --- | --- |
| gov.il: website, national login, personal area | gov.il, login.gov.il, my.gov.il | ✅ open |
| Government payments | ecom.gov.il/voucherspa | ✅ open |
| GoVisit, government appointments | govisit.gov.il | ✅ open |
| Embassies and consulates, mission pages | embassies.gov.il/newyork | ✅ open |
| Har HaKesef | itur.mof.gov.il | ✅ open |
| Har HaBituach | harb.cma.gov.il | ✅ open |
| Bank of Israel | boi.org.il | ✅ open |
| Bituach Leumi, website and personal area | btl.gov.il, ps.btl.gov.il | ✅ open |
| [Israel Tax Authority, website and personal area](https://superstablevpn.ca/en/guides/israel-tax-authority-from-abroad/) | misim.gov.il, secapp.taxes.gov.il | ❌ blocked |

### Courts, debts and property

| Service | Address | From abroad |
| --- | --- | --- |
| Net HaMishpat, courts | court.gov.il | ✅ open |
| Hotza'a LaPoal, personal area | publicsso.eca.gov.il | ✅ open |
| [Tabu extract](https://superstablevpn.ca/en/guides/tabu-extract-from-abroad/) | mekarkein-online.justice.gov.il | ❌ blocked |
| Israel Land Authority, personal area | my.land.gov.il | ✅ open |
| [Fines collection centre](https://superstablevpn.ca/en/guides/israeli-fines-from-abroad/) | mgk.eca.gov.il | ❌ blocked |

### Health funds

| Service | Address | From abroad |
| --- | --- | --- |
| Maccabi | online.maccabi4u.co.il | ✅ open |
| Meuhedet | login.meuhedet.co.il | ✅ open |
| [Clalit](https://superstablevpn.ca/en/guides/clalit-online-from-abroad/) | e-services.clalit.co.il | ❌ blocked |
| [Leumit, website and personal area](https://superstablevpn.ca/en/guides/leumit-from-abroad/) | leumit.co.il, online.leumit.co.il | ❌ blocked |

### Hospitals

| Service | Address | From abroad |
| --- | --- | --- |
| Ichilov, personal medical record | tasmc.org.il/bewell | ✅ open |
| Shaare Zedek, patient portal | customerportal.szmc.org.il | ✅ open |
| [Sheba, personal area](https://superstablevpn.ca/en/guides/sheba-connect-from-abroad/) | shebaconnect.sheba.co.il | ❌ blocked |
| [Rambam, Rambam4U](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | 4u.rambam.health.gov.il | ❌ blocked |
| [Assuta, whole site](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | assuta.co.il | ❌ blocked |
| [Wolfson](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-wolfson.idgmc.org | ❌ blocked |
| [Galilee Medical Center](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-gmc.idgmc.org | ❌ blocked |
| [Hillel Yaffe](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-hillel-yaffe.idgmc.org | ❌ blocked |
| [Shamir — Assaf Harofeh](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-shamir.idgmc.org | ❌ blocked |
| [Poriya](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-poria.idgmc.org | ❌ blocked |
| [Ziv](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-ziv.idgmc.org | ❌ blocked |
| [Bnai Zion](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-bnei-zion.idgmc.org | ❌ blocked |
| [Barzilai](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-barzilai.idgmc.org | ❌ blocked |
| [Mazor](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-mazor.idgmc.org | ❌ blocked |
| [Abarbanel](https://superstablevpn.ca/en/guides/israeli-hospital-portals-from-abroad/) | apollo-abarbanel.idgmc.org | ❌ blocked |

### Banks and credit cards

| Service | Address | From abroad |
| --- | --- | --- |
| Hapoalim | login.bankhapoalim.co.il | ✅ open |
| Leumi | hb2.bankleumi.co.il | ✅ open |
| Discount | start.telebank.co.il | ✅ open |
| Mercantile | mercantile.co.il | ✅ open |
| Mizrahi-Tefahot, login window | mizrahi-tefahot.co.il | ✅ open |
| First International, login window | fibi.co.il | ✅ open |
| Isracard | digital.isracard.co.il | ✅ open |
| Max | max.co.il/login | ✅ open |
| Cal | digital-web.cal-online.co.il | ✅ open |
| Bit, website | bitpay.co.il | ✅ open |

### Investments

| Service | Address | From abroad |
| --- | --- | --- |
| [IBI, trading and personal area](https://superstablevpn.ca/en/guides/israeli-brokerage-from-abroad/) | sparkibi.ordernet.co.il, mycapital.ibi.co.il | ❌ blocked |
| Meitav Trade | customers.meitav.co.il/v2/login/loginTrade | ✅ open |
| [Psagot Trade](https://superstablevpn.ca/en/guides/israeli-brokerage-from-abroad/) | trade.psagot.co.il | ❌ blocked |
| Excellence, trading and personal area | extradepro.xnes.co.il, xnes.co.il | ✅ open |

### Pension, insurance and payslips

| Service | Address | From abroad |
| --- | --- | --- |
| Harel, login page | harel-group.co.il | ✅ open |
| Menora | menoramivt.co.il/customer-login | ✅ open |
| Phoenix | my.fnx.co.il | ✅ open |
| Meitav | customers.meitav.co.il | ✅ open |
| Altshuler Shaham | online.as-invest.co.il | ✅ open |
| Clal, login window | clalbit.co.il | ✅ open |
| [Pension clearing house (HaMislaka HaPensionit)](https://superstablevpn.ca/en/guides/mislaka-from-abroad/) | swiftness.co.il | ❌ blocked |
| [Migdal, website and personal area](https://superstablevpn.ca/en/guides/israeli-pension-fund-from-abroad/) | migdal.co.il, my.migdal.co.il | ❌ blocked |
| Hilannet | net.hilan.co.il | ✅ open |
| Malam | malam-payroll.com | ✅ open |
| Michpal+, payslips | michpaliram.co.il | ✅ open |

### Municipalities, water and gas

| Service | Address | From abroad |
| --- | --- | --- |
| Israel Electric Company | iec.co.il/login | ✅ open |
| Mei Sheva, Beersheba, personal area | mast.co.il | ✅ open |
| [Mei Avivim, Tel Aviv, personal area](https://superstablevpn.ca/en/guides/tel-aviv-arnona-from-abroad/) | myavivim.co.il | ❌ blocked |
| [Mei Carmel, Haifa, personal area](https://superstablevpn.ca/en/guides/haifa-arnona-from-abroad/) | city4u.co.il | ❌ blocked |
| [Hagihon, Jerusalem, whole site](https://superstablevpn.ca/en/guides/jerusalem-arnona-from-abroad/) | hagihon.co.il | ❌ blocked |
| [Supergas, whole site](https://superstablevpn.ca/en/guides/israeli-gas-company-from-abroad/) | supergas-power.co.il | ❌ blocked |
| [Amisragas, whole site](https://superstablevpn.ca/en/guides/israeli-gas-company-from-abroad/) | amisragas.co.il | ❌ blocked |
| [CityPay, municipal bills](https://superstablevpn.ca/en/guides/israeli-payments-from-abroad/) | citypay.co.il | ❌ blocked |
| [Tel Aviv-Yafo municipality](https://superstablevpn.ca/en/guides/tel-aviv-arnona-from-abroad/) | tel-aviv.gov.il | ❌ blocked |
| [Jerusalem municipality](https://superstablevpn.ca/en/guides/jerusalem-arnona-from-abroad/) | jerusalem.muni.il | ❌ blocked |
| [Haifa municipality](https://superstablevpn.ca/en/guides/haifa-arnona-from-abroad/) | haifa.muni.il | ❌ blocked |
| [Beersheba municipality](https://superstablevpn.ca/en/guides/beersheba-arnona-from-abroad/) | beer-sheva.muni.il | ❌ blocked |
| [Rishon LeZion municipality, website and personal area, including water](https://superstablevpn.ca/en/guides/rishon-lezion-arnona-from-abroad/) | rishonlezion.muni.il, my.rishonlezion.muni.il | ❌ blocked |

### Telecom and TV

| Service | Address | From abroad |
| --- | --- | --- |
| Bezeq, website and personal area | bezeq.co.il, my.bezeq.co.il | ✅ open |
| Partner, personal area | partner.co.il | ✅ open |
| Cellcom, personal area | cellcom.co.il | ✅ open |
| Pelephone, personal area | pelephone.co.il | ✅ open |
| Golan Telecom, personal area | golantelecom.co.il | ✅ open |
| 019 Mobile, personal area | 019mobile.co.il | ✅ open |
| [Bezeq International](https://superstablevpn.ca/en/guides/bezeq-international-from-abroad/) | bezeqint.net | ❌ blocked |
| [HOT](https://superstablevpn.ca/en/guides/hot-from-abroad/) | hot.net.il | ❌ blocked |
| [HOT Mobile](https://superstablevpn.ca/en/guides/hot-mobile-from-abroad/) | hotmobile.co.il | ❌ blocked |
| [Yes](https://superstablevpn.ca/en/guides/yes-tv-from-abroad/) | yes.co.il | ❌ blocked |

### Transport

| Service | Address | From abroad |
| --- | --- | --- |
| Police fines, appeal form | govforms.gov.il | ✅ open |
| Rav-Kav Online | ravkavonline.co.il | ✅ open |
| [Pango, personal area](https://superstablevpn.ca/en/guides/pango-from-abroad/) | pango.co.il | ❌ blocked |
| Carmel Tunnels, personal area | carmeltunnels.co.il | ✅ open |
| [Fast Lane](https://superstablevpn.ca/en/guides/kvish-6-from-abroad/) | fastlane.co.il | ❌ blocked |
| [Route 6](https://superstablevpn.ca/en/guides/kvish-6-from-abroad/) | kvish6.co.il | ❌ blocked |

### Army

| Service | Address | From abroad |
| --- | --- | --- |
| IDF reservists' site, personal area | miluim.idf.il | ✅ open |
| [IDF soldiers' personal area](https://superstablevpn.ca/en/guides/idf-portals-from-abroad/) | my.idf.il | ❌ blocked |
| [IDF Prat portal and certificates](https://superstablevpn.ca/en/guides/idf-portals-from-abroad/) | prat.idf.il, ishurim.prat.idf.il | ❌ blocked |

### Education

| Service | Address | From abroad |
| --- | --- | --- |
| Technion, student portal | students.technion.ac.il | ✅ open |
| Tel Aviv University, student personal area | my.tau.ac.il | ✅ open |
| Hebrew University, student information | orbitlive.huji.ac.il | ✅ open |
| Ben-Gurion University, portal | portal.bgu.ac.il | ✅ open |
| [Ministry of Education, bagrut certificate](https://superstablevpn.ca/en/guides/israeli-school-portals-from-abroad/) | students.education.gov.il | ❌ blocked |
| [Bar-Ilan, personal area](https://superstablevpn.ca/en/guides/israeli-school-portals-from-abroad/) | inbar.biu.ac.il | ❌ blocked |
| [Mashov](https://superstablevpn.ca/en/guides/israeli-school-portals-from-abroad/) | web.mashov.info | ❌ blocked |
| [Webtop](https://superstablevpn.ca/en/guides/israeli-school-portals-from-abroad/) | webtop.smartschool.co.il | ❌ blocked |

### Shopping for family

| Service | Address | From abroad |
| --- | --- | --- |
| [Shufersal Online, login](https://superstablevpn.ca/en/guides/israeli-supermarket-delivery-from-abroad/) | shufersal.co.il | ❌ blocked |
| Victory Online | victoryonline.co.il | ✅ open |
| Super-Pharm | shop.super-pharm.co.il | ✅ open |
| BuyMe, gift cards | buyme.co.il | ✅ open |
| [Rami Levy](https://superstablevpn.ca/en/guides/israeli-supermarket-delivery-from-abroad/) | rami-levy.co.il | ❌ blocked |
| [Yad2](https://superstablevpn.ca/en/guides/yad2-from-abroad/) | yad2.co.il | ❌ blocked |

### Other

| Service | Address | From abroad |
| --- | --- | --- |
| Kol Zchut | kolzchut.org.il | ✅ open |
| [Israel Post](https://superstablevpn.ca/en/guides/israel-post-from-abroad/) | israelpost.co.il | ❌ blocked |

## Who maintains this

The check is run by [SuperStableVPN](https://superstablevpn.ca/en/), a service that gives Israelis abroad a static IP from a range of Israeli residential addresses. The blocked sites we tested through it all opened; the list is in the [write-up](https://superstablevpn.ca/en/guides/israeli-sites-access-check/).

Found a mistake or a site that changed? Open an issue.

## License and citation

The data is published under [CC BY 4.0](LICENSE): use it freely, with attribution.

> Rozenberg, A. (2026). *Israeli websites that block access from abroad: 106 sites checked on 23 October 2026* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25027318 · https://superstablevpn.ca/en/guides/israeli-sites-access-check/
