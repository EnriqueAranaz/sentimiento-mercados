# Empresas descartadas

Son cotizadas que el agente propuso y que se decidió **no dar de alta** en la tabla `empresas`. Las aplica el
agente clasificador según la sección 14 de `docs/criterios_clasificacion.md` (v3.9):

- Si la noticia solo trata de una empresa descartada, **no es relevante**, con motivo *Fuera de alcance (Latam, India…)*.
- Si la noticia tiene otros objetos, se anotan esos y la empresa descartada no.
- No se vuelven a proponer en `empresas_nuevas`.

Criterios generales de alta y descarte:
- **Se dan de alta** las grandes de EE. UU. y Europa (desde el 22/11/2026, **mínimo ~5.000 M**; antes ~4.000 M), y **todas las españolas del Mercado Continuo**,
  aunque sean pequeñas, salvo las microcotizadas (20/11/2026).
- **Se descartan** las microcotizadas (también las del Continuo) y las pequeñas extranjeras, los bancos regionales de EE. UU., las españolas de
  **BME Growth** o **Euronext Growth** (mercados de crecimiento) y las que no cotizan.
- El criterio es el **tamaño**: se descartan los bancos regionales **pequeños** de EE. UU., no los bancos de EE. UU.
  medianos o grandes (U.S. Bancorp o PNC se dan de alta).

`clasificacion/cargar.py` lee la primera columna de esta tabla. Si se añade una empresa, hay que mantener el formato.

| Empresa | Ticker | Motivo | Decisión |
|---|---|---|---|
| Pennon Group | LSE:PNN | Pequeña (menos de ~4.000 M) | 27/10/2026 |
| SES | EURONEXT:SESG | Pequeña (menos de ~4.000 M) | 27/10/2026 |
| Canal+ | LSE:CAN | Pequeña (menos de ~4.000 M) | 27/10/2026 |
| Implantica | OMXSTO:IMP_A_SDB | Microcotizada | 27/10/2026 |
| Tieto | OMXHEX:TIETO | Pequeña (menos de ~4.000 M) | 27/10/2026 |
| TechTarget | NASDAQ:TTGT | Microcotizada | 27/10/2026 |
| Ceconomy | XETR:CEC | Pequeña (menos de ~4.000 M) | 27/10/2026 |
| UniFirst | NYSE:UNF | Pequeña (menos de ~4.000 M) | 27/10/2026 |
| Woodlands Financial Services | OTC:WDFN | Banco regional de EE. UU. | 27/10/2026 |
| GomSpace | OMXSTO:GOMX | Microcotizada | 27/10/2026 |
| Artiva Biotherapeutics | NASDAQ:ARTV | Microcotizada | 27/10/2026 |
| Blueharbor Bank | OTC:BLHK | Banco regional de EE. UU. | 27/10/2026 |
| Auburn National Bancorporation | NASDAQ:AUBN | Banco regional de EE. UU. | 27/10/2026 |
| MidCap Financial Investment | NASDAQ:MFIC | Microcotizada | 27/10/2026 |
| Photocure | OSL:PHO | Pequeña extranjera | 28/10/2026 |
| Hunting | LSE:HTG | Pequeña extranjera | 28/10/2026 |
| Condis | — | No cotiza | 28/10/2026 |
| OPay | — | No cotiza | 28/10/2026 |
| Virtualware | EURONEXT:ALVIR | Cotiza en mercado de crecimiento | 28/10/2026 |
| Aktia Bank | OMXHEX:AKTIA | Pequeña extranjera | 28/10/2026 |
| Morguard | TSX:MRC | Pequeña extranjera | 28/10/2026 |
| Wendy's | NASDAQ:WEN | Pequeña extranjera | 28/10/2026 |
| Corticeira Amorim | EURONEXT:COR | Pequeña extranjera | 28/10/2026 |
| HomeTrust Bancshares | NYSE:HTB | Banco regional de EE. UU. | 28/10/2026 |
| Versant Media | NASDAQ:VSNT | Pequeña (menos de ~4.000 M) | 28/10/2026 |
| Eutelsat | EURONEXT:ETL | Pequeña extranjera | 29/10/2026 |
| Werner Enterprises | NASDAQ:WERN | Pequeña extranjera | 29/10/2026 |
| F&M Bank | OTC:FMBM | Banco regional pequeño de EE. UU. | 29/10/2026 |
| Northeast Indiana Bancorp | OTC:NIDB | Banco regional pequeño de EE. UU. | 29/10/2026 |
| Oxford Bank Corporation | OTC:OXBC | Banco regional pequeño de EE. UU. | 29/10/2026 |
| CareView Communications | OTC:CRVW | Microcotizada | 29/10/2026 |
| Fortune Minerals | TSX:FT | Microcotizada | 29/10/2026 |
| Median Technologies | EURONEXT:ALMDT | Cotiza en mercado de crecimiento | 29/10/2026 |
| Perrigo | NYSE:PRGO | Pequeña (menos de ~4.000 M) | 29/10/2026 |
| LLYC | BME:LLYC | Cotiza en mercado de crecimiento | 30/10/2026 |
| Algonquin Power & Utilities | TSX:AQN | Pequeña extranjera | 31/10/2026 |
| Hinge Health | NYSE:HNGE | Pequeña (menos de ~4.000 M) | 03/11/2026 |
| Hiscox | LSE:HSX | Pequeña (menos de ~4.000 M) | 03/11/2026 |
| Insight Enterprises | NASDAQ:NSIT | Pequeña (menos de ~4.000 M) | 03/11/2026 |
| Iveco Group | MIL:IVG | Comprada por Tata Motors (India) | 03/11/2026 |
| Teva Pharmaceutical | NYSE:TEVA | Fuera de alcance (Israel) | 03/11/2026 |
| CVR Energy | NYSE:CVI | Pequeña (menos de ~4.000 M) | 04/11/2026 |
| Coupang | NYSE:CPNG | Negocio en Asia (Corea), aunque cotice en NYSE | 05/11/2026 |
| Cipher Digital | NASDAQ:CIFR | Minería de bitcoin (cripto) | 05/11/2026 |
| Greencoat Renewables | — | Pequeña extranjera | 05/11/2026 |
| CEVASA | BME:CEV | Microcotizada (fixing) | 06/11/2026 |
| Caris Life Sciences | NASDAQ:CAI | Pequeña (menos de ~4.000 M) | 06/11/2026 |
| Datavault AI | NASDAQ:DVLT | Microcotizada | 06/11/2026 |
| Gold Reserve | TSXV:GRZ | Microcotizada | 06/11/2026 |
| Tetragon Financial Group | EURONEXT:TFG | Pequeña (menos de ~4.000 M) | 06/11/2026 |
| Extreme Networks | NASDAQ:EXTR | Pequeña (menos de ~4.000 M) | 06/11/2026 |
| Under Armour | NYSE:UA | Pequeña (menos de ~4.000 M) | 06/11/2026 |
| Firefly Aerospace | NASDAQ:FLY | Pequeña (menos de ~4.000 M) | 06/11/2026 |
| Associated Banc-Corp | NYSE:ASB | Banco regional de EE. UU. | 06/11/2026 |
| Carmila | EURONEXT:CARM | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Organon | NYSE:OGN | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Man Group | LSE:EMG | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| NextDecade | NASDAQ:NEXT | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| EverCommerce | NASDAQ:EVCM | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Innodata | NASDAQ:INOD | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Voyager Technologies | NYSE:VOYG | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Mach Natural Resources | NYSE:MNR | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Westshore Terminals | TSX:WTE | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| FIGS | NYSE:FIGS | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Biglari Holdings | NYSE:BH | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Pollard Banknote | TSX:PBL | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| AngioDynamics | NASDAQ:ANGO | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Holley | NYSE:HLLY | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Taiga Building Products | TSX:TBL | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Runway Growth Finance | NASDAQ:RWAY | Pequeña (menos de ~4.000 M) | 08/11/2026 |
| Big Rock Brewery | TSX:BR | Microcotizada | 08/11/2026 |
| Avalon Holdings | AMEX:AWX | Microcotizada | 08/11/2026 |
| Chicago Rivet & Machine | AMEX:CVR | Microcotizada | 08/11/2026 |
| Quoin Pharmaceuticals | NASDAQ:QNRX | Microcotizada | 08/11/2026 |
| TEN Holdings | NASDAQ:XHLD | Microcotizada | 08/11/2026 |
| bioAffinity Technologies | NASDAQ:BIAF | Microcotizada | 08/11/2026 |
| Karnalyte Resources | TSX:KRN | Microcotizada | 08/11/2026 |
| Light AI | NEO:ALGO | Microcotizada | 08/11/2026 |
| ZYUS Life Sciences | TSXV:ZYUS | Microcotizada | 08/11/2026 |
| Soligenix | NASDAQ:SNGX | Microcotizada | 08/11/2026 |
| YYForce | NASDAQ:YFOR | Microcotizada | 08/11/2026 |
| FB Bancorp | NASDAQ:FBLA | Banco regional pequeño de EE. UU. | 08/11/2026 |
| Codan | ASX:CDA | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Titan America | NYSE:TTAM | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Apple Hospitality REIT | NYSE:APLE | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Openlane | NYSE:OPLN | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Delek US Holdings | NYSE:DK | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Alight | NYSE:ALIT | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Sable Offshore | NYSE:SOC | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Kestra Medical Technologies | NASDAQ:KMTS | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Vir Biotechnology | NASDAQ:VIR | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| United States Antimony | AMEX:UAMY | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| SI-BONE | NASDAQ:SIBN | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| The Children's Place | NASDAQ:PLCE | Microcotizada | 09/11/2026 |
| Zura Bio | NASDAQ:ZURA | Microcotizada | 09/11/2026 |
| Realbotix | TSXV:XBOT | Microcotizada | 09/11/2026 |
| Sypris Solutions | NASDAQ:SYPR | Microcotizada | 09/11/2026 |
| Innovative Eyewear | NASDAQ:LUCY | Microcotizada | 09/11/2026 |
| Ternium | NYSE:TX | Negocio en Latam (México y Argentina), aunque cotice en NYSE | 09/11/2026 |
| Onterris | NYSE:ONT | Tamaño no verificado; sin interés | 09/11/2026 |
| Greenfire Resources | NYSE:GFR | Pequeña (menos de ~4.000 M) | 09/11/2026 |
| Via Transportation | NYSE:VIA | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Cactus | NYSE:WHD | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Resideo Technologies | NYSE:REZI | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| StubHub | NYSE:STUB | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| ITV | LSE:ITV | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Digi International | NASDAQ:DGII | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Energy Vault | NYSE:NRGV | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Diodes | NASDAQ:DIOD | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Burford Capital | NYSE:BUR | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Kyivstar Group | NASDAQ:KYIV | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Capri Holdings | NYSE:CPRI | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| B&M European Value Retail | LSE:BME | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| IWG | LSE:IWG | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Savills | LSE:SVS | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| WEBTOON Entertainment | NASDAQ:WBTN | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| ArcBest | NASDAQ:ARCB | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Grocery Outlet | NASDAQ:GO | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Sally Beauty | NYSE:SBH | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Teekay Tankers | NYSE:TNK | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Lumexa Imaging | NASDAQ:LMRI | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Lithium Americas | NYSE:LAC | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Atalaya Mining | LSE:ATYM | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Avio | MIL:AVIO | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Vesuvius | LSE:VSVS | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Meren Energy | TSX:MER | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| CorMedix | NASDAQ:CRMD | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| EVgo | NASDAQ:EVGO | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| loanDepot | NYSE:LDI | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| NGL Energy Partners | NYSE:NGL | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Ballard Power Systems | NASDAQ:BLDP | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Mutares | XETR:MUX | Pequeña (menos de ~4.000 M) | 12/11/2026 |
| Valneva | EURONEXT:VLA | Microcotizada | 12/11/2026 |
| B&G Foods | NYSE:BGS | Microcotizada | 12/11/2026 |
| Carlsmed | NASDAQ:CARL | Microcotizada | 12/11/2026 |
| Agilyx | OSL:AGLX | Microcotizada | 12/11/2026 |
| Repay Holdings | NASDAQ:RPAY | Microcotizada | 12/11/2026 |
| Senseonics | NASDAQ:SENS | Microcotizada | 12/11/2026 |
| Surrozen | NASDAQ:SRZN | Microcotizada | 12/11/2026 |
| Douglas Elliman | NYSE:DOUG | Microcotizada | 12/11/2026 |
| American Rebel | NASDAQ:AREB | Microcotizada | 12/11/2026 |
| BridgeBio Oncology Therapeutics | NASDAQ:BBOT | Microcotizada | 12/11/2026 |
| Palisade Bio | NASDAQ:PALI | Microcotizada | 12/11/2026 |
| Inovio Pharmaceuticals | NASDAQ:INO | Microcotizada | 12/11/2026 |
| Exagen | NASDAQ:XGN | Microcotizada | 12/11/2026 |
| SHF Holdings | NASDAQ:SHFS | Microcotizada | 12/11/2026 |
| Rocket One | NASDAQ:RKTO | Microcotizada | 12/11/2026 |
| Black Rock Coffee Bar | NASDAQ:BRCB | Microcotizada | 12/11/2026 |
| Draganfly | NASDAQ:DPRO | Microcotizada | 12/11/2026 |
| Eupraxia Pharmaceuticals | TSX:EPRX | Microcotizada | 12/11/2026 |
| Gevo | NASDAQ:GEVO | Microcotizada | 12/11/2026 |
| Satellogic | NASDAQ:SATL | Microcotizada | 12/11/2026 |
| Spire Global | NYSE:SPIR | Microcotizada | 12/11/2026 |
| iBio | NASDAQ:IBIO | Microcotizada | 12/11/2026 |
| OptimizeRx | NASDAQ:OPRX | Microcotizada | 12/11/2026 |
| BC Partners Lending | NASDAQ:BCIC | Microcotizada | 12/11/2026 |
| AGI Inc | NYSE:AGBK | Microcotizada | 12/11/2026 |
| Alibaba | NYSE:BABA | Negocio en Asia (China), aunque cotice en NYSE | 12/11/2026 |
| Digi Spain | BME:DIGIS | Duplicado de Digi Communications (ya en la tabla) | 12/11/2026 |
| Gulfport Energy | NYSE:GPOR | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Ashland | NYSE:ASH | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| NGEx Minerals | TSX:NGEX | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| CG Oncology | NASDAQ:CGON | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Denali Therapeutics | NASDAQ:DNLI | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Mobico Group | LSE:MCG | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Fnac Darty | EURONEXT:FNAC | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Altri | ELI:ALTR | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| BW LPG | OSL:BWLPG | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Okeanis Eco Tankers | NYSE:ECO | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Uniti Group | NASDAQ:UNIT | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Cogent Communications | NASDAQ:CCOI | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Papa John's | NASDAQ:PZZA | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Driven Brands | NASDAQ:DRVN | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Agios Pharmaceuticals | NASDAQ:AGIO | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Alphatec Holdings | NASDAQ:ATEC | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Ardent Health | NYSE:ARDT | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Beam Therapeutics | NASDAQ:BEAM | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| BioCryst Pharmaceuticals | NASDAQ:BCRX | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Evommune | NYSE:EVMN | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Alumis | NASDAQ:ALMS | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Heartflow | NASDAQ:HTFL | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Immatics | NASDAQ:IMTX | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Novocure | NASDAQ:NVCR | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| AbCellera Biologics | NASDAQ:ABCL | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Cullinan Therapeutics | NASDAQ:CGEM | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| GH Research | NASDAQ:GHRS | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Crescent Biopharma | NASDAQ:CBIO | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| EyePoint | NASDAQ:EYPT | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| SS Innovations International | NASDAQ:SSII | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| GO Residential REIT | TSX:GO.U | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| AEVEX | NYSE:AVEX | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Forgent Power Solutions | NYSE:FPS | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| FuelCell Energy | NASDAQ:FCEL | Pequeña (menos de ~4.000 M) | 14/11/2026 |
| Stamper Oil & Gas | TSXV:STMP | Microcotizada | 14/11/2026 |
| American Shared Hospital Services | AMEX:AMS | Microcotizada | 14/11/2026 |
| Presurance Holdings | NASDAQ:PRHI | Microcotizada | 14/11/2026 |
| Candel Therapeutics | NASDAQ:CADL | Microcotizada | 14/11/2026 |
| Horizon Technology Finance | NASDAQ:HRZN | Microcotizada | 14/11/2026 |
| Angel Studios | NYSE:ANGX | Microcotizada | 14/11/2026 |
| Fractyl Health | NASDAQ:GUTS | Microcotizada | 14/11/2026 |
| KinderCare Learning | NYSE:KLC | Microcotizada | 14/11/2026 |
| LifeMD | NASDAQ:LFMD | Microcotizada | 14/11/2026 |
| Intellinetics | AMEX:INLX | Microcotizada | 14/11/2026 |
| Toppoint Holdings | AMEX:TOPP | Microcotizada | 14/11/2026 |
| Blue Chip Capital Group | OTC:BCCG | Microcotizada | 14/11/2026 |
| Kapsch TrafficCom | VIE:KTCG | Microcotizada | 14/11/2026 |
| Eurobattery Minerals | NGM:BAT | Microcotizada | 14/11/2026 |
| Avalo Therapeutics | NASDAQ:AVTX | Microcotizada | 14/11/2026 |
| BioAge Labs | NASDAQ:BIOA | Microcotizada | 14/11/2026 |
| Context Therapeutics | NASDAQ:CNTX | Microcotizada | 14/11/2026 |
| Larimar Therapeutics | NASDAQ:LRMR | Microcotizada | 14/11/2026 |
| PepGen | NASDAQ:PEPG | Microcotizada | 14/11/2026 |
| Hannun | BME:HNN | Cotiza en mercado de crecimiento | 14/11/2026 |
| CNB Financial | NASDAQ:CCNE | Banco regional pequeño de EE. UU. | 14/11/2026 |
| Amylyx Pharmaceuticals | NASDAQ:AMLX | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Dave | NASDAQ:DAVE | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Empire State Realty Trust | NYSE:ESRT | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Evotec | XETR:EVT | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| ImmunityBio | NASDAQ:IBRX | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Iovance Biotherapeutics | NASDAQ:IOVA | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| IQM Quantum Computers | OMXHEX:IQMX | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Kennametal | NYSE:KMT | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Mueller Water Products | NYSE:MWA | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Pursuit Attractions and Hospitality | NYSE:PRSU | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Shoals Technologies | NASDAQ:SHLS | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Sinch | OMXSTO:SINCH | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Target Hospitality | NASDAQ:TH | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Trump Media & Technology Group | NASDAQ:DJT | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Wizz Air | LSE:WIZZ | Pequeña (menos de ~4.000 M) | 16/11/2026 |
| Compass Therapeutics | NASDAQ:CMPX | Microcotizada | 16/11/2026 |
| Edgemode | OTC:EDGM | Microcotizada | 16/11/2026 |
| Fireweed Metals | TSXV:FWZ | Microcotizada | 16/11/2026 |
| FreeCast | NASDAQ:CAST | Microcotizada | 16/11/2026 |
| InflaRx | NASDAQ:IFRX | Microcotizada | 16/11/2026 |
| Keros Therapeutics | NASDAQ:KROS | Microcotizada | 16/11/2026 |
| Morguard Real Estate Investment Trust | TSX:MRT.UN | Microcotizada | 16/11/2026 |
| Millicom | NASDAQ:TIGO | Negocio en Latam, aunque cotice en Nasdaq | 16/11/2026 |
| Pony AI | NASDAQ:PONY | Negocio en Asia (China), aunque cotice en EE. UU. | 16/11/2026 |
| Tuya | NYSE:TUYA | Negocio en Asia (China), aunque cotice en EE. UU. | 16/11/2026 |
| Tompkins Financial | AMEX:TMP | Banco regional pequeño de EE. UU. | 16/11/2026 |
| NCR Atleos | NYSE:NATL | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Centuri Holdings | NYSE:CTRI | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Guardian Pharmacy Services | NYSE:GRDN | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Infleqtion | NYSE:INFQ | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Princes Group | LSE:PRN | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| NewPrinces | MIL:NWL | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Fubo | NYSE:FUBO | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| LuxExperience | NYSE:LUXE | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Red Cat Holdings | NASDAQ:RCAT | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Paratus Energy Services | OSL:PLSV | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| Zinzino | OMXSTO:ZZ_B | Pequeña (menos de ~4.000 M) | 17/11/2026 |
| accesso Technology Group | LSE:ACSO | Microcotizada | 17/11/2026 |
| ACG Metals | LSE:ACG | Microcotizada | 17/11/2026 |
| MindMaze Therapeutics | SIX:MMTX | Microcotizada | 17/11/2026 |
| Aytu BioPharma | NASDAQ:AYTU | Microcotizada | 17/11/2026 |
| Kyntra Bio | NASDAQ:KYNB | Microcotizada | 17/11/2026 |
| INVE Technologies | NASDAQ:INVE | Microcotizada | 17/11/2026 |
| Ameris Bancorp | NYSE:ABCB | Banco regional de EE. UU. | 17/11/2026 |
| Energizer | NYSE:ENR | Pequeña (menos de ~4.000 M) | 18/11/2026 |
| BrightSpire Capital | NYSE:BRSP | Pequeña (menos de ~4.000 M) | 18/11/2026 |
| Bally's | NYSE:BALY | Pequeña (menos de ~4.000 M) | 18/11/2026 |
| Capricor Therapeutics | NASDAQ:CAPR | Microcotizada | 18/11/2026 |
| MapLight Therapeutics | NASDAQ:MPLT | Microcotizada | 18/11/2026 |
| Innate Pharma | EURONEXT:IPH | Microcotizada | 18/11/2026 |
| JD.com | NASDAQ:JD | Negocio en Asia (China), aunque cotice en Nasdaq | 18/11/2026 |
| Bitdeer Technologies | NASDAQ:BTDR | Minería de bitcoin (cripto) | 18/11/2026 |
| MFE-MediaForEurope | MIL:MFEB | pequeña de menos de ~4.000 M | 19/11/2026 |
| Harley-Davidson | NYSE:HOG | pequeña de menos de ~4.000 M | 19/11/2026 |
| Inchcape | LSE:INCH | pequeña de menos de ~4.000 M | 19/11/2026 |
| Johnson Matthey | LSE:JMAT | pequeña de menos de ~4.000 M | 19/11/2026 |
| Rotork | LSE:ROR | pequeña de menos de ~4.000 M | 19/11/2026 |
| BellRing Brands | NYSE:BRBR | pequeña de menos de ~4.000 M | 19/11/2026 |
| Viridian Therapeutics | NASDAQ:VRDN | pequeña de menos de ~4.000 M | 19/11/2026 |
| Phreesia | NYSE:PHR | pequeña de menos de ~4.000 M | 19/11/2026 |
| Enovix | NASDAQ:ENVX | pequeña de menos de ~4.000 M | 19/11/2026 |
| Dar Global | LSE:DAR | pequeña de menos de ~4.000 M | 19/11/2026 |
| Boiron | EURONEXT:BOI | pequeña de menos de ~4.000 M | 19/11/2026 |
| EnQuest | LSE:ENQ | pequeña de menos de ~4.000 M | 19/11/2026 |
| Codere Online | NASDAQ:CDRO | microcotizada | 19/11/2026 |
| inTEST | AMEX:INTT | microcotizada | 19/11/2026 |
| AI Era | OTC:AERA | microcotizada | 19/11/2026 |
| NeOnc Technologies | NASDAQ:NTHI | microcotizada | 19/11/2026 |
| Air Industries Group | AMEX:AIRI | microcotizada | 19/11/2026 |
| Rimini Street | NASDAQ:RMNI | microcotizada | 19/11/2026 |
| Steele Bancorp | OTC:STLE | banco regional de EE. UU. | 19/11/2026 |
| Four Corners Property Trust | NYSE:FCPT | pequeña de menos de ~4.000 M | 20/11/2026 |
| Mitie | LSE:MTO | pequeña de menos de ~4.000 M | 20/11/2026 |
| Ingevity | NYSE:NGVT | pequeña de menos de ~4.000 M | 20/11/2026 |
| GoodRx | NASDAQ:GDRX | pequeña de menos de ~4.000 M | 20/11/2026 |
| MNTN | NYSE:MNTN | pequeña de menos de ~4.000 M | 20/11/2026 |
| Oculis | NASDAQ:OCS | pequeña de menos de ~4.000 M | 20/11/2026 |
| FMC | NYSE:FMC | pequeña de menos de ~4.000 M | 20/11/2026 |
| Ayco Grupo Inmobiliario | BME:AYC | microcotizada | 20/11/2026 |
| Liwe Española | BME:LIW | microcotizada | 20/11/2026 |
| Wallbox | NYSE:WBX | microcotizada | 20/11/2026 |
| Aardvark Therapeutics | NASDAQ:AARD | microcotizada | 20/11/2026 |
| Anteris Technologies | NASDAQ:AVR | microcotizada | 20/11/2026 |
| Better Home & Finance | NASDAQ:BETR | microcotizada | 20/11/2026 |
| FrontView REIT | NYSE:FVR | microcotizada | 20/11/2026 |
| Immunic | NASDAQ:IMUX | microcotizada | 20/11/2026 |
| New Amsterdam Invest | EURONEXT:NAI | microcotizada | 20/11/2026 |
| Nexxen International | NASDAQ:NEXN | fuera de alcance (Latam, Asia, Israel) | 20/11/2026 |
| Futu Holdings | NASDAQ:FUTU | fuera de alcance (Latam, Asia, Israel) | 20/11/2026 |
| BBB Foods | NYSE:TBBB | fuera de alcance (Latam, Asia, Israel) | 20/11/2026 |
| Gorilla Technology | NASDAQ:GRRR | fuera de alcance (Latam, Asia, Israel) | 20/11/2026 |
| Mechanics Bancorp | NASDAQ:MCHB | banco regional de EE. UU. | 20/11/2026 |
| Everforth | NYSE:EFOR | sin verificar (empresa y tamaño desconocidos) | 20/11/2026 |
| Holaluz | BME:HLZ | BME Growth | 20/11/2026 |
| Enphase Energy | NASDAQ:ENPH | en el límite (~4.000 M) | 22/11/2026 |
| Upstart | NASDAQ:UPST | en el límite (~4.000 M) | 22/11/2026 |
| Vallourec | EURONEXT:VK | en el límite (~4.000 M) | 22/11/2026 |
| Fermi | NASDAQ:FRMI | pequeña de menos de ~4.000 M | 22/11/2026 |
| NMI Holdings | NASDAQ:NMIH | pequeña de menos de ~4.000 M | 22/11/2026 |
| LifeStance Health | NASDAQ:LFST | pequeña de menos de ~4.000 M | 22/11/2026 |
| Buckle | NYSE:BKE | pequeña de menos de ~4.000 M | 22/11/2026 |
| STAAR Surgical | NASDAQ:STAA | pequeña de menos de ~4.000 M | 22/11/2026 |
| Ichor Holdings | NASDAQ:ICHR | pequeña de menos de ~4.000 M | 22/11/2026 |
| Yesway | NASDAQ:YSWY | pequeña de menos de ~4.000 M | 22/11/2026 |
| SELLAS Life Sciences | NASDAQ:SLS | microcotizada | 22/11/2026 |
| 4D Molecular Therapeutics | NASDAQ:FDMT | microcotizada | 22/11/2026 |
| Alto Neuroscience | NYSE:ANRO | microcotizada | 22/11/2026 |
| MeiraGTx | NASDAQ:MGTX | microcotizada | 22/11/2026 |
| ProQR Therapeutics | NASDAQ:PRQR | microcotizada | 22/11/2026 |
| Rocket Pharmaceuticals | NASDAQ:RCKT | microcotizada | 22/11/2026 |
| SKYX Platforms | NASDAQ:SKYX | microcotizada | 22/11/2026 |
| Vox Royalty | NASDAQ:VOXR | microcotizada | 22/11/2026 |
| Theriva Biologics | AMEX:TOVX | microcotizada | 22/11/2026 |
| Acrivon Therapeutics | NASDAQ:ACRV | microcotizada | 22/11/2026 |
| C4 Therapeutics | NASDAQ:CCCC | microcotizada | 22/11/2026 |
| Enanta Pharmaceuticals | NASDAQ:ENTA | microcotizada | 22/11/2026 |
| Lexeo Therapeutics | NASDAQ:LXEO | microcotizada | 22/11/2026 |
| Maritime Launch Services | NEO:MAXQ | microcotizada | 22/11/2026 |
| Honda | TSE:7267 | fuera de alcance (Asia) | 22/11/2026 |
| SoftBank Group | TSE:9984 | fuera de alcance (Asia) | 22/11/2026 |
| Jinxin Technology | NASDAQ:NAMI | fuera de alcance (Asia) | 22/11/2026 |
| GDS Holdings | NASDAQ:GDS | fuera de alcance (Asia) | 22/11/2026 |
| WeRide | NASDAQ:WRD | fuera de alcance (Asia) | 22/11/2026 |
| XPeng | NYSE:XPEV | fuera de alcance (Asia) | 22/11/2026 |
| BitGo | NYSE:BTGO | cripto | 22/11/2026 |
| Lazard | NYSE:LAZ | en el límite (4.000–5.000 M) | 24/11/2026 |
| Moelis & Company | NYSE:MC | en el límite (4.000–5.000 M) | 24/11/2026 |
| Valvoline | NYSE:VVV | en el límite (4.000–5.000 M) | 24/11/2026 |
| Kymera Therapeutics | NASDAQ:KYMR | en el límite (4.000–5.000 M) | 24/11/2026 |
| LondonMetric Property | LSE:LMP | en el límite (4.000–5.000 M) | 24/11/2026 |
| Cranswick | LSE:CWK | pequeña de menos de ~5.000 M | 24/11/2026 |
| Drax | LSE:DRX | pequeña de menos de ~5.000 M | 24/11/2026 |
| BioArctic | OMXSTO:BIOA_B | pequeña de menos de ~5.000 M | 24/11/2026 |
| Cadeler | NYSE:CDLR | pequeña de menos de ~5.000 M | 24/11/2026 |
| Arhaus | NASDAQ:ARHS | pequeña de menos de ~5.000 M | 24/11/2026 |
| Ocular Therapeutix | NASDAQ:OCUL | pequeña de menos de ~5.000 M | 24/11/2026 |
| Fluence Energy | NASDAQ:FLNC | pequeña de menos de ~5.000 M | 24/11/2026 |
| Canadian Solar | NASDAQ:CSIQ | pequeña de menos de ~5.000 M | 24/11/2026 |
| Worldline | EURONEXT:WLN | pequeña de menos de ~5.000 M | 24/11/2026 |
| Seco | MIL:IOT | microcotizada | 24/11/2026 |
| Rock Tech Lithium | TSXV:RCK | microcotizada | 24/11/2026 |
| E3 Lithium | TSXV:ETL | microcotizada | 24/11/2026 |
| Namib Minerals | NASDAQ:NAMM | microcotizada | 24/11/2026 |
| Dogwood Therapeutics | NASDAQ:DWTX | microcotizada | 24/11/2026 |
| Jadestone Energy | LSE:JSE | microcotizada | 24/11/2026 |
| Arteche | BME:ART | BME Growth | 24/11/2026 |
| AngloGold Ashanti | NYSE:AU | fuera de alcance (negocio en África) | 24/11/2026 |
| Ambarella | NASDAQ:AMBA | pequeña de menos de ~5.000 M | 25/11/2026 |
| Terex | NYSE:TEX | pequeña de menos de ~5.000 M | 25/11/2026 |
| Rémy Cointreau | EURONEXT:RCO | pequeña de menos de ~5.000 M | 25/11/2026 |
| Kohl's | NYSE:KSS | pequeña de menos de ~5.000 M | 25/11/2026 |
| Monro | NASDAQ:MNRO | microcotizada | 25/11/2026 |
| Dakota Gold | AMEX:DC | microcotizada | 25/11/2026 |
| CaliberCos | NASDAQ:CWD | microcotizada | 25/11/2026 |
| Z Squared | NASDAQ:ZSQR | microcotizada | 25/11/2026 |
| Bright Horizon Energy | NYSE:HZN | sin verificar (empresa y tamaño desconocidos) | 25/11/2026 |
| Standard Nuclear | NYSE:STDN | sin verificar (empresa y tamaño desconocidos) | 25/11/2026 |
| Globant | NYSE:GLOB | fuera de alcance (negocio en Latam) | 25/11/2026 |
| Ormat Technologies | NYSE:ORA | en el límite (~5.000 M) | 26/11/2026 |
| National Vision Holdings | NASDAQ:EYE | pequeña de menos de ~5.000 M | 26/11/2026 |
| Hill & Smith | LSE:HILS | pequeña de menos de ~5.000 M | 26/11/2026 |
| Whirlpool | NYSE:WHR | pequeña de menos de ~5.000 M | 26/11/2026 |
| WebBeds | ASX:WEB | pequeña de menos de ~5.000 M | 26/11/2026 |
| Adentra | TSX:ADEN | pequeña de menos de ~5.000 M | 26/11/2026 |
| Array Technologies | NASDAQ:ARRY | pequeña de menos de ~5.000 M | 26/11/2026 |
| Endava | NYSE:DAVA | microcotizada | 26/11/2026 |
| XPLR Infrastructure | NYSE:XIFR | microcotizada | 26/11/2026 |
| Norse Atlantic Airways | OSL:NORSE | microcotizada | 26/11/2026 |
| Suncrete | NASDAQ:RMIX | microcotizada | 26/11/2026 |
| Lleida.net | BME:LLN | microcotizada | 26/11/2026 |
| Allfunds | EURONEXT:ALLFG | en el límite (4.000–5.000 M) | 29/11/2026 |
| Transocean | NYSE:RIG | en el límite (4.000–5.000 M) | 29/11/2026 |
| Icahn Enterprises | NASDAQ:IEP | en el límite (4.000–5.000 M) | 29/11/2026 |
| Cousins Properties | NYSE:CUZ | en el límite (4.000–5.000 M) | 29/11/2026 |
| MDA Space | TSX:MDA | en el límite (4.000–5.000 M) | 29/11/2026 |
| Tidewater | NYSE:TDW | pequeña de menos de ~5.000 M | 29/11/2026 |
| Alarm.com | NASDAQ:ALRM | pequeña de menos de ~5.000 M | 29/11/2026 |
| Stoke Therapeutics | NASDAQ:STOK | pequeña de menos de ~5.000 M | 29/11/2026 |
| Immunocore | NASDAQ:IMCR | pequeña de menos de ~5.000 M | 29/11/2026 |
| Laurentian Bank of Canada | TSX:LB | pequeña de menos de ~5.000 M | 29/11/2026 |
| Compass Minerals | NYSE:CMP | pequeña de menos de ~5.000 M | 29/11/2026 |
| PennyMac Mortgage Investment Trust | NYSE:PMT | pequeña de menos de ~5.000 M | 29/11/2026 |
| BJ's Restaurants | NASDAQ:BJRI | pequeña de menos de ~5.000 M | 29/11/2026 |
| Universal Insurance Holdings | NYSE:UVE | pequeña de menos de ~5.000 M | 29/11/2026 |
| Lumibird | EURONEXT:LBIRD | pequeña de menos de ~5.000 M | 29/11/2026 |
| Nektar Therapeutics | NASDAQ:NKTR | pequeña de menos de ~5.000 M | 29/11/2026 |
| AXT | NASDAQ:AXTI | pequeña de menos de ~5.000 M | 29/11/2026 |
| York Space Systems | NYSE:YSS | pequeña de menos de ~5.000 M | 29/11/2026 |
| Redwood Trust | NYSE:RWT | microcotizada | 29/11/2026 |
| Destiny Tech100 | NYSE:DXYZ | microcotizada | 29/11/2026 |
| Devonian Health Group | TSXV:GSD | microcotizada | 29/11/2026 |
| Flyte Aviation | AMEX:VJET | microcotizada | 29/11/2026 |
| HeartSciences | NASDAQ:HSCS | microcotizada | 29/11/2026 |
| American Atomics | CSE:NUKE | microcotizada | 29/11/2026 |
| Silver Viper Minerals | TSXV:VIPR | microcotizada | 29/11/2026 |
| Naploy | OTC:NPLY | microcotizada | 29/11/2026 |
| QHSLab | OTC:USAQ | microcotizada | 29/11/2026 |
| Desarrollos Especiales de Sistemas de Anclaje (Desa) | BME:DESA | microcotizada | 29/11/2026 |
| General de Alquiler de Maquinaria (GAM) | BME:GAM | microcotizada | 29/11/2026 |
| Urbar Ingenieros | BME:URB | microcotizada | 29/11/2026 |
| Scottish Mortgage Investment Trust | LSE:SMT | fondo cotizado (no es empresa) | 29/11/2026 |
| SemiLEDs | NASDAQ:LEDS | fuera de alcance (Asia) | 29/11/2026 |
| Clariant | SIX:CLN | pequeña de menos de ~5.000 M | 30/11/2026 |
| Academy Sports and Outdoors | NASDAQ:ASO | pequeña de menos de ~5.000 M | 30/11/2026 |
| VusionGroup | EURONEXT:VU | pequeña de menos de ~5.000 M | 30/11/2026 |
| GEO Group | NYSE:GEO | pequeña de menos de ~5.000 M | 30/11/2026 |
| RXO | NYSE:RXO | pequeña de menos de ~5.000 M | 30/11/2026 |
| Derwent London | LSE:DLN | pequeña de menos de ~5.000 M | 30/11/2026 |
| Ermenegildo Zegna | NYSE:ZGN | pequeña de menos de ~5.000 M | 30/11/2026 |
| Landis+Gyr | SIX:LAND | pequeña de menos de ~5.000 M | 30/11/2026 |
| Minerals Technologies | NYSE:MTX | pequeña de menos de ~5.000 M | 30/11/2026 |
| Biotest | XETR:BIO | pequeña de menos de ~5.000 M | 30/11/2026 |
| FirstGroup | LSE:FGP | pequeña de menos de ~5.000 M | 30/11/2026 |
| Phathom Pharmaceuticals | NASDAQ:PHAT | pequeña de menos de ~5.000 M | 30/11/2026 |
| Andersen Group | NYSE:ANDG | pequeña de menos de ~5.000 M | 30/11/2026 |
| Lindian Resources | ASX:LIN | microcotizada | 30/11/2026 |
| DBV Technologies | EURONEXT:DBV | microcotizada | 30/11/2026 |
| FTAI Infrastructure | NASDAQ:FIP | microcotizada | 30/11/2026 |
| Movado Group | NYSE:MOV | microcotizada | 30/11/2026 |
| Protara Therapeutics | NASDAQ:TARA | microcotizada | 30/11/2026 |
| Hudson Pacific Properties | NYSE:HPP | microcotizada | 30/11/2026 |
| Tactile Systems Technology | NASDAQ:TCMD | microcotizada | 30/11/2026 |
| Silicius | BME:SCIO | microcotizada | 30/11/2026 |
| Crocs | NASDAQ:CROX | en el límite (4.000–5.000 M) | 02/12/2026 |
| NEPI Rockcastle | JSE:NRP | en el límite (4.000–5.000 M) | 02/12/2026 |
| IPG Photonics | NASDAQ:IPGP | pequeña de menos de ~5.000 M | 02/12/2026 |
| Solvay | EURONEXT:SOLB | pequeña de menos de ~5.000 M | 02/12/2026 |
| Asana | NYSE:ASAN | pequeña de menos de ~5.000 M | 02/12/2026 |
| Grindr | NYSE:GRND | pequeña de menos de ~5.000 M | 02/12/2026 |
| Forvia | EURONEXT:FRVIA | pequeña de menos de ~5.000 M | 02/12/2026 |
| Quantum Computing Inc. | NASDAQ:QUBT | pequeña de menos de ~5.000 M | 02/12/2026 |
| Nano Nuclear Energy | NASDAQ:NNE | pequeña de menos de ~5.000 M | 02/12/2026 |
| Chemung Financial | NASDAQ:CHMG | pequeña de menos de ~5.000 M | 02/12/2026 |
| Cerence | NASDAQ:CRNC | microcotizada | 02/12/2026 |
| Orrön Energy | OMXSTO:ORRON | microcotizada | 02/12/2026 |
| SciBase | OMXSTO:SCIB | microcotizada | 02/12/2026 |
| Northwest Biotherapeutics | OTC:NWBO | microcotizada | 02/12/2026 |
| Portsmouth Square | OTC:PRSI | microcotizada | 02/12/2026 |
| InterGroup | NASDAQ:INTG | microcotizada | 02/12/2026 |
| Corporación América Airports | NYSE:CAAP | fuera de alcance (Latam, Asia o sin verificar) | 02/12/2026 |
| VinFast | NASDAQ:VFS | fuera de alcance (Latam, Asia o sin verificar) | 02/12/2026 |
| Nscale | NYSE:NSCL | fuera de alcance (Latam, Asia o sin verificar) | 02/12/2026 |
| Archer Aviation | NYSE:ACHR | en el límite (4.000–5.000 M) | 05/12/2026 |
| BGC Group | NASDAQ:BGC | en el límite (4.000–5.000 M) | 05/12/2026 |
| British Land | LSE:BLND | en el límite (4.000–5.000 M) | 05/12/2026 |
| Enpro | NYSE:NPO | en el límite (4.000–5.000 M) | 05/12/2026 |
| ESCO Technologies | NYSE:ESE | en el límite (4.000–5.000 M) | 05/12/2026 |
| Lucid Group | NASDAQ:LCID | en el límite (4.000–5.000 M) | 05/12/2026 |
| Matson | NYSE:MATX | en el límite (4.000–5.000 M) | 05/12/2026 |
| Mirion Technologies | NYSE:MIR | en el límite (4.000–5.000 M) | 05/12/2026 |
| ONE Gas | NYSE:OGS | en el límite (4.000–5.000 M) | 05/12/2026 |
| Protagonist Therapeutics | NASDAQ:PTGX | en el límite (4.000–5.000 M) | 05/12/2026 |
| Remitly Global | NASDAQ:RELY | en el límite (4.000–5.000 M) | 05/12/2026 |
| Sabra Health Care REIT | NASDAQ:SBRA | en el límite (4.000–5.000 M) | 05/12/2026 |
| Science Applications International (SAIC) | NASDAQ:SAIC | en el límite (4.000–5.000 M) | 05/12/2026 |
| Sotera Health | NASDAQ:SHC | en el límite (4.000–5.000 M) | 05/12/2026 |
| American Eagle Outfitters | NYSE:AEO | pequeña de menos de ~5.000 M | 05/12/2026 |
| Blue Bird | NASDAQ:BLBD | pequeña de menos de ~5.000 M | 05/12/2026 |
| C3.ai | NYSE:AI | pequeña de menos de ~5.000 M | 05/12/2026 |
| H.B. Fuller | NYSE:FUL | pequeña de menos de ~5.000 M | 05/12/2026 |
| Harmony Biosciences | NASDAQ:HRMY | pequeña de menos de ~5.000 M | 05/12/2026 |
| Helios Technologies | NYSE:HLIO | pequeña de menos de ~5.000 M | 05/12/2026 |
| Malibu Boats | NASDAQ:MBUU | pequeña de menos de ~5.000 M | 05/12/2026 |
| Northwest Natural Holding | NYSE:NWN | pequeña de menos de ~5.000 M | 05/12/2026 |
| PagerDuty | NYSE:PD | pequeña de menos de ~5.000 M | 05/12/2026 |
| Red Violet | NASDAQ:RDVT | pequeña de menos de ~5.000 M | 05/12/2026 |
| SEALSQ | NASDAQ:LAES | pequeña de menos de ~5.000 M | 05/12/2026 |
| Sinclair | NASDAQ:SBGI | pequeña de menos de ~5.000 M | 05/12/2026 |
| SolarEdge Technologies | NASDAQ:SEDG | pequeña de menos de ~5.000 M | 05/12/2026 |
| Victoria's Secret | NYSE:VSCO | pequeña de menos de ~5.000 M | 05/12/2026 |
| W.A.G Payment Solutions (Eurowag) | LSE:WPS | pequeña de menos de ~5.000 M | 05/12/2026 |
| Wealthfront | NASDAQ:WLTH | pequeña de menos de ~5.000 M | 05/12/2026 |
| ChargePoint | NYSE:CHPT | microcotizada | 05/12/2026 |
| Genesco | NYSE:GCO | microcotizada | 05/12/2026 |
| Lakewood-Amedex Biotherapeutics | NASDAQ:LABT | microcotizada | 05/12/2026 |
| Molecular Partners | SIX:MOLN | microcotizada | 05/12/2026 |
| NWPX Infrastructure | NASDAQ:NWPX | microcotizada | 05/12/2026 |
| Orion Group Holdings | NYSE:ORN | microcotizada | 05/12/2026 |
| Saker Aviation Services | OTC:SKAS | microcotizada | 05/12/2026 |
| Sky Harbour Group | NYSE:SKYH | microcotizada | 05/12/2026 |
| Torrid | NYSE:CURV | microcotizada | 05/12/2026 |
| Southern Copper | NYSE:SCCO | fuera de alcance (Latam / Asia) | 05/12/2026 |
| Leo International Precision Health | XETR:LEOW | fuera de alcance (Latam / Asia) | 05/12/2026 |
| Hut 8 | NASDAQ:HUT | cripto (minera de bitcoin) | 05/12/2026 |
| TeraWulf | NASDAQ:WULF | cripto (minera de bitcoin) | 05/12/2026 |
| TSK Electrónica y Electricidad | — | duplicado de TSK (BME:TSK) | 05/12/2026 |
| New Jersey Resources | NYSE:NJR | en el límite (4.000–5.000 M); umbral ~5.000 M | 08/12/2026 |
| Spire | NYSE:SR | en el límite (4.000–5.000 M); umbral ~5.000 M | 08/12/2026 |
| SL Green Realty | NYSE:SLG | en el límite (4.000–5.000 M); umbral ~5.000 M | 08/12/2026 |
| Brighthouse Financial | NASDAQ:BHF | pequeña de menos de ~5.000 M | 08/12/2026 |
| DXC Technology | NYSE:DXC | pequeña de menos de ~5.000 M | 08/12/2026 |
| Tutor Perini | NYSE:TPC | pequeña de menos de ~5.000 M | 08/12/2026 |
| Vera Therapeutics | NASDAQ:VERA | pequeña de menos de ~5.000 M | 08/12/2026 |
| QuidelOrtho | NASDAQ:QDEL | pequeña de menos de ~5.000 M | 08/12/2026 |
| BKV | NYSE:BKV | pequeña de menos de ~5.000 M | 08/12/2026 |
| Camping World | NYSE:CWH | pequeña de menos de ~5.000 M | 08/12/2026 |
| Rapid7 | NASDAQ:RPD | pequeña de menos de ~5.000 M | 08/12/2026 |
| Moonpig Group | LSE:MOON | pequeña de menos de ~5.000 M | 08/12/2026 |
| Verastem Oncology | NASDAQ:VSTM | pequeña de menos de ~5.000 M | 08/12/2026 |
| Lucara Diamond | TSX:LUC | microcotizada | 08/12/2026 |
| Solidion Technology | NASDAQ:STI | microcotizada | 08/12/2026 |
| SomnoMed | ASX:SOM | microcotizada | 08/12/2026 |
| Cibus | NASDAQ:CBUS | microcotizada | 08/12/2026 |
| GenSight Biologics | EURONEXT:SIGHT | microcotizada | 08/12/2026 |
| Biomolecular Life Holdings | OTC:BIOM | microcotizada | 08/12/2026 |
| tk accelis | XETR:TKCC | sin verificar (¿escisión de thyssenkrupp?); tamaño desconocido | 08/12/2026 |
| TUI | XETR:TUI1 | en el límite (4.000–5.000 M); umbral ~5.000 M | 10/12/2026 |
| Navan | NASDAQ:NAVN | en el límite (4.000–5.000 M); umbral ~5.000 M | 10/12/2026 |
| TG Therapeutics | NASDAQ:TGTX | en el límite (4.000–5.000 M); umbral ~5.000 M | 10/12/2026 |
| RTL Group | XETR:RRTL | en el límite (4.000–5.000 M); umbral ~5.000 M | 10/12/2026 |
| KB Home | NYSE:KBH | en el límite (4.000–5.000 M); umbral ~5.000 M | 10/12/2026 |
| Americold Realty Trust | NYSE:COLD | en el límite (4.000–5.000 M); umbral ~5.000 M | 10/12/2026 |
| Sopra Steria | EURONEXT:SOP | pequeña de menos de ~5.000 M | 10/12/2026 |
| Scorpio Tankers | NYSE:STNG | pequeña de menos de ~5.000 M | 10/12/2026 |
| Manchester United | NYSE:MANU | pequeña de menos de ~5.000 M | 10/12/2026 |
| Pepco Group | GPW:PCO | pequeña de menos de ~5.000 M | 10/12/2026 |
| Hafnia | OSL:HAFNI | pequeña de menos de ~5.000 M | 10/12/2026 |
| Jet2 | LSE:JET2 | pequeña de menos de ~5.000 M | 10/12/2026 |
| Ströer | XETR:SAX | pequeña de menos de ~5.000 M | 10/12/2026 |
| Balfour Beatty | LSE:BBY | pequeña de menos de ~5.000 M | 10/12/2026 |
| Mesoblast | ASX:MSB | pequeña de menos de ~5.000 M | 10/12/2026 |
| ManpowerGroup | NYSE:MAN | pequeña de menos de ~5.000 M | 10/12/2026 |
| M6 Métropole Télévision | EURONEXT:MMT | pequeña de menos de ~5.000 M | 10/12/2026 |
| TF1 | EURONEXT:TFI | pequeña de menos de ~5.000 M | 10/12/2026 |
| WisdomTree | NYSE:WT | pequeña de menos de ~5.000 M | 10/12/2026 |
| Wave Life Sciences | NASDAQ:WVE | pequeña de menos de ~5.000 M | 10/12/2026 |
| United Natural Foods | NYSE:UNFI | pequeña de menos de ~5.000 M | 10/12/2026 |
| G-III Apparel Group | NASDAQ:GIII | pequeña de menos de ~5.000 M | 10/12/2026 |
| MBX Biosciences | NASDAQ:MBX | pequeña de menos de ~5.000 M | 10/12/2026 |
| XP Power | LSE:XPP | microcotizada | 10/12/2026 |
| Korro Bio | NASDAQ:KRRO | microcotizada | 10/12/2026 |
| Petco Health and Wellness | NASDAQ:WOOF | microcotizada | 10/12/2026 |
| Inventiva | EURONEXT:IVA | microcotizada | 10/12/2026 |
| Jack in the Box | NASDAQ:JACK | microcotizada | 10/12/2026 |
| Powerus | NASDAQ:PUSA | microcotizada | 10/12/2026 |
| Windward Bio | NASDAQ:WWB | microcotizada | 10/12/2026 |
| Lycia Therapeutics | NASDAQ:LYCA | microcotizada | 10/12/2026 |
| X-Energy | NASDAQ:XE | sin verificar (empresa y tamaño) | 10/12/2026 |
| Vivmark Residential | NYSE:VMRK | sin verificar (empresa y tamaño) | 10/12/2026 |
