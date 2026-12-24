---
bibliography: references.bib
csl: vancouver.csl
link-citations: true
---

# Large language model–based auditing of scientific articles: protocol for tool development and a cross-sectional meta-epidemiological study of medical research articles

Hidehiro Someko, Keisuke Anan, Akiko Eto-Kimura, Kenichi Kano, Kentaro Ishida, Tasuku Inaba, Tomohiro Takayama, Takao Kaneko, Daijo Shiratsuchi, Munenori Honda, Eisuke Dohi, Yuki Kataoka

- **Hidehiro Someko, MD**

  - ORCID: 0000-0002-7195-2055

  - Department of Internal Medicine, Nagoya Tokushukai General Hospital, 2-52 Kozojikitai, Kasugai, Aichi, 487-0016, Japan

  - Scientific Research Works Peer Support Group (SRWS-PSG), Osaka, Japan

- **Keisuke Anan, MD, DrPH**

  - ORCID: 0000-0002-2701-7334

  - Division of Respiratory Medicine, Saiseikai Kumamoto Hospital, 5-3-1 Chikami, Minami-ku, Kumamoto, 861-4193, Japan

  - Scientific Research WorkS Peer Support Group (SRWS-PSG), Osaka, Japan

- **Akiko Eto-Kimura, MD, PhD**

  - ORCID: 0009-0004-1233-1496

  - AMS Landmark Clinic, 2-2-1-1 Minatomirai, Nishi-ku, Yokohama 220-0012, Japan

  - Scientific Research WorkS Peer Support Group (SRWS-PSG), Osaka, Japan

- **Kenichi Kano, MD**

  - Department of Pharmacoepidemiology, Graduate School of Medicine, Kyoto University, Kyoto, Japan

- **Kentaro Ishida, MD**

  - Department of Gynecology and Obstetrics, Graduate School of Medicine, Kyoto University, 54 Shogoin Kawahara-cho, Sakyo-ku, Kyoto 606-8507, Japan

- **Tasuku Inaba, PT**

  - Department of Rehabilitation Medicine, The Jikei University School of Medicine, Tokyo, Japan

  - Department of Physical Rehabilitation, National Center Hospital, National Center of Neurology and Psychiatry, Tokyo, Japan

  - Medical Economics Division, Health Insurance Bureau, Ministry of Health, Labour and Welfare, Tokyo, Japan

- **Tomohiro Takayama, MD**

  - Kyoto University Hospital, Kyoto, Japan

- **Takao Kaneko, PT**

  - Department of Psychiatry, Seichiryo Hospital, Nagoya, Japan

  - Scientific Research WorkS Peer Support Group (SRWS-PSG), Osaka, Japan

- **Daijo Shiratsuchi, PhD, PT**

  - Department of Physical Therapy, School of Health Sciences, Faculty of Medicine, Kagoshima University, 8-35-1 Sakuragaoka, Kagoshima, 890-8544, Japan

- **Munenori Honda, MD, MPH, PhD**

  - Department of Gastroenterology and Hepatology, Faculty of Life Sciences, Kumamoto University, 1-1-1 Honjo, Chuo-ku, Kumamoto 860-8556, Japan

  - Department of Medical Information Technology and Administration Planning, Kumamoto University Hospital, 1-1-1 Honjo, Chuo-ku, Kumamoto 860-8556, Japan

  - Department of Pharmacoepidemiology, Graduate School of Medicine, Kyoto University, Kyoto, Japan

- **Eisuke Dohi, MD, PhD**

  - Department of Mental Disorders, National Institute of Neuroscience, National Center of Neurology and Psychiatry, 4-1-1 Ogawa Higashicho, Kodaira-shi, Tokyo, 187-8551, Japan

  - Center for Education in Healthcare Innovation, Institute of Science Tokyo, Tokyo, Japan

- **Yuki Kataoka, MD, MPH, DrPH**

  - ORCID: 0000-0001-7982-5213

  - Center for Postgraduate Clinical Training and Career Development, Nagoya University Hospital, 65, Tsurumai-cho, Showa‑ku, Nagoya‑city, Aichi, Japan

  - Center for Medical Education, Graduate School of Medicine, Nagoya University, 65, Tsurumai-cho, Showa‑ku, Nagoya‑city, Aichi, Japan

  - Scientific Research Works Peer Support Group (SRWS-PSG), Osaka, Japan

  - Department of Internal Medicine, Kyoto Min-iren Asukai Hospital, Tanaka Asukai-cho 89, Sakyo-ku, Kyoto 606-8226, Japan

  - Department of Healthcare Epidemiology, Kyoto University Graduate School of Medicine / School of Public Health, Yoshida Konoe-cho, Sakyo-ku, Kyoto 606-8501, Japan

  - Department of International and Community Oral Health, Tohoku University Graduate School of Dentistry, 4-1, Seiryo-machi, Aoba-ku, Sendai, Miyagi, 980-8575, Japan

Correspondence: Hidehiro Someko, MD hidehirosomeko@gmail.com

## 1. Background

Science rests on the correctness of what is published. To safeguard that correctness, the publication process is built as a series of checks: authors verify their own manuscript, peer reviewers scrutinise it, and editorial staff check it again before publication [@GoldbeckWood1999]. Among the functions that empirical studies attribute to manuscript peer review, safeguarding publication by filtering and quality-controlling manuscripts before acceptance is the one most often described, and the reporting quality that reviewers are expected to assess explicitly includes internal consistency [@Masood2026]. Because of this layered structure, a published article is generally taken to be correct.

Research has shown that this expectation does not hold. Articles that have passed through every one of these checks are found, once published, to contain problems that the checks did not catch. These have been described under several names and studied by largely separate literatures: internal reporting discrepancies, defined as pairs of statements within a single manuscript that cannot both be true, which authors of systematic reviews encounter when extracting data [@Puljak2020]; numerical inconsistencies between an abstract and the body of the same article, reported in 18% to 68% of abstracts across six medical journals [@Pitkin1999] and confirmed repeatedly since [@Ward2004; @Fontelo2013; @Kamel2023; @Li2017]; spin, in which the reporting of outcomes and conclusions does not correspond to what the article itself reports [@Chiu2017]; and errors in figures, including internal contradictions, discrepancies with the article text, and visual distortion of numerical data, found in 40% of graphics in one emergency-medicine journal and reproduced in an audit of JAMA graphs [@Cooper2001; @Cooper2002]. Nor do the checks appear to be strengthenable by exhortation or expertise. A randomized trial found that instructing authors to verify their manuscripts did not prevent these defects [@Pitkin1998]. When 607 peer reviewers were each sent papers containing nine deliberately inserted major errors, they detected roughly three [@Schroter2008]; short training courses raised this only slightly, and the gain was no longer apparent six months later [@Schroter2004]. When 260 readers were asked to look specifically for discrepancies in a clinical trial report, only 11.5% noticed more than a tenth of them, giving a 95% probability that any single alerted reader misses a given discrepancy [@Cole2015]. The same empirical literature lists among the shortcomings of peer review its limited impact on the quality of reporting and its reliance on unrealistic expectations of reviewers’ time and thoroughness [@Masood2026].

Large language models could strengthen this safeguarding function, performing the checking at a scale that manual verification cannot reach and across an entire article rather than one section of it; empirical work on the use of artificial intelligence in peer review remains scarce [@Masood2026]. Evaluations of large language models for appraising published articles have so far concentrated on adherence to reporting checklists [@Sanmarchi2023; @Alharbi2024; @Chen2026; @Wrightson2025; @Srinivasan2025; @Forero2025; @Kataoka2026], a task requiring subjective judgement. The problems above are different in kind: each is settled by placing two locations in the same article side by side, and can therefore be adjudicated objectively. Outside medicine, an analogous approach has been used to quantify objective errors in published machine-learning papers [@Bianchi2025]. Whether large language models can detect such problems in medical research articles, and at what cost, are both unknown.

This study has two objectives. First, we will describe the frequency and severity of pipeline-detected, adjudicated findings in published medical research articles, in top-ranked general medical journals and in openly licensed journal articles, across four domains: internal reporting discrepancies, graphical errors, spin, and citation errors. Second, we will evaluate whether low-cost detection configurations can reproduce the findings of a high-performance multi-model pipeline, and at what LLM API cost per article.

## 2. Methods

### 2.1 Study design

Cross-sectional meta-epidemiological study of published medical research articles, with a nested comparison of detection configurations. A within-article reporting defect as defined in Section 2.4 is the target condition. Defects will be ascertained by the detection pipeline (Section 2.5), each flag it raises being adjudicated by two raters or, where the rule of Section 2.4 applies, by a large language model; the sensitivity of that pipeline is not estimated, so the frequencies it yields are lower bounds. In the nested comparison (Section 2.6) each lower-cost configuration is the index test and the confirmed findings of the full pipeline are the reference standard; that comparison will be reported in accordance with the STARD-AI statement where applicable [@Sounderajah2025]. This protocol will be maintained in a public repository (https://github.com/SomekoHnmy/scientific-article-auditor). Any amendments will be incorporated into the repository as they are made, with the date and content of each change documented in the version history.

![Study workflow](figures/detection-pipeline-flowchart.jpg)

**Figure 1.** Study workflow. From each stratum 160 eligible articles are drawn; ten per stratum are set aside for the development pilot, and the remaining 300 form the main sample. One detection pipeline is built on the 124-article benchmark, checked for false positives on the 20 set-aside articles, frozen, and applied to the main sample; the runs for Domains A to C on the main sample begin once their components are frozen, while adjudication of the 20 articles is being completed (Section 2.5). Every flag it raises on those 300 articles is adjudicated by two raters or, outside the spin domain, by a large language model where three of its runs agree with a confidence of at least 0.8 (Section 2.4); the confirmed findings are the descriptive result, and those in a random subsample of 50 articles serve as the reference standard against which lower-cost configurations are evaluated.

### 2.2 Sampling frame and eligibility

We will sample articles from two strata defined by rule.

**Stratum 1 (top-ranked journals).** Original research articles, including systematic reviews, published in 2025 in the ten highest-ranked eligible journals after excluding Nature Reviews Disease Primers, based on Journal Impact Factor in the Journal Citation Reports category “Medicine, General & Internal” [@Clarivate2025]. The input is the publisher’s version-of-record PDF; author manuscripts deposited in PubMed Central are not used, since they may differ from the version of record in layout and content.

**Stratum 2 (open-access benchmark stratum).** Original research articles, including systematic reviews, published in 2025 in MEDLINE-indexed journals, whose full text is available in the PubMed Central Open Access subset under a CC BY or CC0 license. No impact-factor cutoff is applied; the MEDLINE restriction sets the editorial standard. The licence restriction allows the annotated full texts to be redistributed as a public benchmark (Section 2.11). No more than 10 articles per journal will be included (the per-journal cap). Articles in this stratum are available both as a publisher PDF and as PMC XML, so 30 of them, randomly selected, will additionally be processed from their PMC XML in an input-format sub-analysis (Section 2.8). These are the first 30 articles of the Stratum 2 main sample in draw order; the draw order is a random permutation, so they are a random sample of the main sample, and they remain in it if it is reduced to its first n. An article among them excluded after the split is replaced by the next article of the main sample in draw order. The selection was fixed on 27 November 2026, after the split and before any processing. Stratum 1 has no XML counterpart, so the sub-analysis is confined to this stratum.

**Original research (both strata)** is research whose results are reported for human participants or populations: clinical trials, observational studies, including studies of aggregate population data, studies of the accuracy of a test or model in identifying a condition in participants, analyses of individual participants' data, including data drawn from records, registries, or public repositories, model-based analyses of human health or health care, such as economic evaluations, and systematic reviews of such studies. Meta-research studies, whose results are measured on published studies, trial registrations, or reviews, such as their methods, reporting, or results, are also original research in this sense. A laboratory or computational study whose results are measured on animals, cells, tissues, or molecules, or on the analytical performance of an assay or device, is not original research in this sense, even when the material is of human origin.

Qualitative studies, whose results are reported as themes or narrative accounts rather than as numerical results, are excluded, since the reporting defects the pipeline detects concern mainly numerical results; mixed-methods studies that report quantitative results are included. This criterion was added on 26 November 2026, after the Stratum 1 sample had been drawn and the first 300 Stratum 2 records screened; no qualitative study was among the 160 Stratum 1 articles.

**Exclusion criteria (both strata):** laboratory or computational studies as defined above, qualitative studies, narrative reviews, case reports, letters and research letters, study protocols, articles retracted as of the search date, and articles published in languages other than English.

Operationalization of eligibility. Article retrieval will be implemented through the NCBI E-utilities and PMC APIs. The full PubMed search strategies for both strata are given in **Appendix 1**.

Licence is not expressible as a PubMed query; for each retrieved PMCID, the open-access status and licence will be taken from the article's metadata in the PMC Cloud Service, which replaced the PMC OA Web Service (oa.fcgi) in August 2026, and only records whose licence is CC BY or CC0 retained. A record for which PMC holds only an author manuscript is excluded, since the publisher PDF is then not available from PMC. A record is also excluded if, when it is checked, its MeSH indexing includes the heading Animals itself (the equivalent of NOT animals[mh:noexp]); a record indexed with neither Humans nor Animals is left to manual screening. This restriction was added on 26 November 2026, after the Stratum 2 search had been run and the first 300 records of the draw order had been checked by machine, but before any record had been screened, because about a third of the records that passed the machine checks reported results on animals, cells, or molecules, or lay outside human health altogether. It is applied to the retrieved records rather than added to the query, so that the search and the draw order made before the change are kept. As first added, it also excluded records without the heading Humans; this was withdrawn on the same day, before any record so excluded had been screened, because meta-research studies, which are original research (above), are often indexed with neither heading, as were two of the four in the Stratum 1 sample. The per-journal cap is applied after this step. Retraction status will be rechecked when eligibility is finalized. Research letters, like news items, commentaries, and replies indexed as journal articles, carry no abstract in PubMed, and no publication type separates them; a record without an abstract in PubMed is therefore excluded as not a full original research article.

Four criteria cannot be expressed reliably in either API and will be applied by manual screening: (i) laboratory or computational studies, whose results are measured on animals, cells, tissues, molecules, or the analytical performance of an assay or device, (ii) qualitative studies as defined above, (iii) study protocols not indexed under "Clinical Trial Protocol"[pt], and (iv) records that are not original research articles although indexed as journal articles, such as commentaries and perspectives. The number of records screened and excluded at each step will be reported in a flow diagram.

Within each stratum, candidate records will be drawn in a reproducible random order without replacement and screened sequentially: the PubMed identifiers retrieved for the stratum are sorted in ascending order and shuffled by a pseudorandom number generator under the fixed seed 20261117. An ineligible record, or in Stratum 2 a record drawn after its journal has reached the per-journal cap, will be skipped and replaced by the next draw. Drawing continues until 160 eligible articles have been accepted in each stratum. Ten per stratum will then be selected at random, assigned to the stage 2 pilot (Section 2.5), and excluded from the main sample; the remaining 150 per stratum constitute the main sample of 300 articles. The main-sample size was determined by feasibility of human adjudication. Because the number of flags per article at the prevalence of the study population is not known in advance, this size may be revised once stage 2 has estimated it. Any revision will rest on stage 2 alone and will be fixed and recorded before any flag from the main sample is read; a reduced sample keeps the first articles of each stratum in draw order, and runs already made on articles beyond it are set aside and their number reported. The sample size used will be reported.

The strata will be sampled in priority order, with Stratum 1 completed before Stratum 2. If an article selected for Stratum 2 has already been included in Stratum 1, it will be retained in Stratum 1, excluded from Stratum 2, and replaced by the next eligible Stratum 2 draw.

An article found ineligible after the split, at any later stage, will be excluded and replaced by the next eligible draw after the last record screened, assigned to the group from which it was removed, the stage 2 pilot or the main sample; replacements needed in both groups are assigned in the order in which the exclusions are found. A replacement is screened under the same criteria, including, in Stratum 2, the machine checks, the overlap with Stratum 1, and the per-journal cap; records skipped earlier under the cap are not reconsidered. A replacement for a main-sample article is appended to the main sample in draw order, so that a reduced main sample keeps the first n. Such an exclusion is made on the nature of the article alone, never on the presence or absence of findings; for each, the date, the stage at which it was found (for example, document retrieval, after pipeline processing, or during adjudication), and the reason are recorded, and the number found after pipeline processing is reported. In Stratum 1, two main-sample articles were so replaced at document retrieval, before any processing.

### 2.3 Article processing

The input for each article is the publisher's version-of-record PDF, which is the canonical source for both strata, and comprises the full text together with those supplementary materials that report results or describe the methods as actually applied; how it is divided across calls is one of the conditions in Section 2.5. Trial protocols, statistical analysis plans, and records of amendments supplied as supplementary materials will be removed before processing, identified from the file name where the publisher supplies them as separate files and from section headings where they are bound into a combined file, and the documents removed from each article will be recorded. Analysis code and data sets, whether supplied as supplementary files or deposited in an external repository, will not be collected or processed: the study does not compare code with the reported methods, run it, or reanalyse data. Tables of results supplied in spreadsheet form are not data sets in this sense and are processed as supplementary materials. A spreadsheet file is supplied as the text of its cells, sheet by sheet, with numbers as the workbook displays them and without page numbers or images. Two articles had spreadsheets too large to be supplied in this form (amendment of 23 December 2026). In one, the numbers in three tables of results for 4,565 proteins, stored with about 15 digits, are rounded to four significant digits, so that each table fits whole in one call. In the other, a list of the diagnosis codes used as exclusion criteria, 46,953 rows of external-cause codes are replaced by one line per diagnostic category giving the number of rows and of codes and the first and last code; these lines are marked as generated by the pipeline, and an error found only among the replaced rows cannot be detected. Both rules were set from the size and type of the files, before either article was submitted to a model and before any flag from the main sample was read; no run already made is affected. Analysis code bound into a combined supplementary file is removed in the same way as an appended protocol, identified from its section heading, and the pages removed are recorded. A difference between such a plan and the report may reflect a legitimate amendment rather than a defect in reporting (Section 2.4). Each PDF will be processed once using the Adobe PDF Extract API. A page that the extraction service cannot process is replaced, in the copy of the file sent for extraction, by an image of the page rendered at 200 dpi that carries the page's words as an invisible text layer at their original positions; before extraction the words of the replaced page are verified to match those of the original, and every replacement is recorded and reported. In stage 2 one page was replaced: a figure drawn with about 89,000 vector elements, on which four extraction attempts each ran for more than ten minutes without a response. The canonical article bundle will comprise the structured JSON output with reading order and page coordinates, tables represented as both machine-readable CSV files and PNG renditions, extracted figure images, and the associated captions and surrounding text. Table-footnote markers and their footnote text will be linked where recoverable, and the table PNG and original PDF retained for verification. Extracted figure images will be supplied to a multimodal model, with the use of an additional OCR transcript varied as described in Section 2.5. On 23 December 2026, after the main-study runs had started, an error was found in the program that assembles the bundles. Where the extraction service returned a table as several images, usually because the table ran over more than one page, the last image was supplied in place of all of them; the text of the tables was complete. The error affected 508 tables in 132 of the 300 articles. It was corrected, and the 535 calls already made with the affected bundles were discarded and made again; their outputs had not been read. In stage 2 it affected 26 tables in nine of the 20 articles; those calls were kept. In one article, nine supplementary files were identical, and the file is supplied once.

The reference list is parsed separately. For every entry carrying a PubMed identifier or a digital object identifier, the record for that identifier will be retrieved from PubMed, Crossref, and OpenAlex. For an entry without one, a record will be matched to the entry as printed: first through the PubMed citation matcher (ECitMatch), from the journal, year, volume, first page, and first author; and, where that gives no unique match, through a Crossref bibliographic search, whose top candidate is accepted only when (i) its title agrees with the printed title after normalization, or reaches a similarity threshold fixed before stage 2, (ii) its first author or year agrees with the entry, and (iii) it is clearly separated from the second candidate. Because the citation matcher queries on the volume and page as printed, the title search is what reaches entries whose volume or page is itself in error. The retrieved or matched record, together with the entry as printed and the route by which it was obtained, is supplied to the models in a call of its own for the citation domain, separate from the call that examines the article (Section 2.5); entries for which no record is retrieved or matched will be marked not checkable, not as non-existent. This retrieval is deterministic and is performed once, before detection, so that models compare a claimed record against a retrieved one without querying any service at inference time.

### 2.4 Target condition and adjudication of flags

This section defines the target condition — the within-article reporting defect — and the procedure by which candidate flags are confirmed against it. Because the procedure is applied only to flagged items, it establishes that a flag is a defect but never that no defect exists elsewhere in an article, so the frequencies reported in Section 2.7 are lower bounds.

**Operational definition of the target condition.** The target condition is a **within-article reporting defect**: a defect in reporting that can be established from the article’s own content — its abstract, main text, tables, figures, and those supplementary materials that report results or describe the methods as actually applied (Section 2.3) — or, for its reference entries, by checking them against the records of public bibliographic catalogues. Four constructs qualify, and are defined in the taxonomy below: statements within the article that cannot all be true as reported, whether against one another or against the definition of what they report, after allowing for rounding (see “Conditions not counted as a finding” below); an error determinable from a graphic alone; reporting that could distort the interpretation of the article’s own results; and a bibliographic claim about one of the article’s own reference entries that the catalogues contradict. Defects requiring judgement about the substance of an external source are outside the definition. A flag that adjudication confirms to be such a defect is a **confirmed finding**, and an article meets the target condition when it carries at least one.

**Taxonomy of within-article reporting defects.** The prespecified taxonomy comprises four top-level domains. Classification is by **type of discrepancy**; the location of the conflicting statements is recorded separately as an attribute of each finding, using the location scheme of Puljak et al. [@Puljak2020] extended to cover supplementary materials. Each confirmed finding receives exactly one category. The full classification, with the source of each category, is given in **Appendix 3**.

1. **Internal reporting discrepancies.** Statements within the same article that cannot all be true as reported [@Francis2013], termed internal reporting discrepancies by Puljak et al. [@Puljak2020]. Most consist of two or more statements that contradict one another; some are established by a single statement that contradicts the definition of what it reports, such as a fractional number of patients or a proportion above 100%. A statement that names which studies, groups, domains, or items have a property presents that list as complete, so it contradicts a table or figure of the same article that shows further members with that property. Categories are numerical and non-numerical. A discrepancy between a figure and the text or a table belongs to this domain, not to the graphical domain, following Puljak et al. [@Puljak2020] and the internal/external distinction of Cooper et al. [@Cooper2001].

2. **Graphical errors.** Errors determinable from the graphic alone, without comparison against text or tables [@Cooper2001]. Graphic-design quality judgements — labelling completeness, visual clarity, adherence to graphing conventions, redundancy, and data density — are excluded.

3. **Spin.** Specific reporting that could distort the interpretation of results and mislead readers [@Boutron2010], restricted to strategies determinable by rule and judged in the article's conclusions (the abstract's conclusions, the main text's Conclusions section, or, where there is none, the last paragraph of the Discussion; Appendix 3). The domain is assessable when the article has an identifiable primary or main result and that result is not statistically significant; it is not restricted by study design, so systematic reviews and observational studies are assessable. A primary outcome reported without a statistical test counts as neither significant nor nonsignificant and is left out (Appendix 3). Where several primary outcomes are named and only some are statistically significant, the domain is assessed in part, as set out in Appendix 3. Categories are drawn from Boutron et al. [@Boutron2010] and, for the systematic-review setting, from Yavchitz et al. [@Yavchitz2016] in the seven-item form used by Nascimento et al. [@Nascimento2020]. Articles that do not meet this condition will be recorded as not assessable for this domain.

4. **Citation errors.** Defects in the bibliographic claims the article makes about its own reference entries, established by comparing each entry with the record retrieved from PubMed, Crossref, and OpenAlex for the PubMed identifier or digital object identifier it gives or, for an entry without one, matched to it as printed (Section 2.3) [@Topaz2026]. Defects that the reference list and the in-text citations show by themselves, without the records, are also citation errors: a work listed under two numbers, a field impossible within one entry, and an in-text citation that names a work other than the entry it points to, or points to no entry. Entries for which no record is retrieved or matched, such as books, websites, and grey literature, are recorded as not checkable and the proportion so excluded is reported. An entry matched without an identifier can carry only a bibliographic field error, since the other categories concern the identifiers an entry gives. Google Scholar is not queried, as it offers no programmatic interface, which makes the count of non-existent references conservative. The counting unit is the reference entry, and each entry receives at most one category, the most severe that applies; for the defects the reference list and citations show by themselves it is the defect, so that a work listed twice is one finding, and each in-text citation pointing to the wrong entry or to none is one.

Defects established from the article’s own content but outside these four domains will be retained as **Other within-article concerns** for exploratory reporting, and excluded from the primary and secondary outcomes and from sensitivity calculations; they are recorded under a single code (Appendix 3). Methodological appropriateness, risk of bias, reporting-guideline adherence, plagiarism, registry discrepancies, discrepancies between the report and its trial protocol, statistical analysis plan, or record of amendments, raw-data errors, and whether a cited work supports the claim made of it are outside scope: each requires judgement about the substance of an external source, or a different evaluative construct. Recurring findings may inform future expansion of the taxonomy but will not be promoted into the prespecified domains after the main study begins.

**Conditions not counted as a finding.** The following are excluded from the definition:

*Rounding.* Compatibility will first be assessed from the intervals implied by the displayed precision. The standard convention is rounding to nearest, under which a value represents an interval extending half a unit of its last reported digit on either side, so “28%” spans 27.5% to 28.5%. Values are rounding-compatible when the intervals or deterministic calculations they imply intersect under this convention: 17/60 = 28.33…% is compatible with “28%”. Truncation toward zero, under which the interval is one-sided and one unit wide, is a standard convention only for quantities conventionally reported in completed units, such as age in completed years.

A discrepancy that ordinary rounding cannot reconcile will not be dismissed merely because it is no more than one unit in the last reported digit. If only an undocumented double-rounding path, or truncation of a quantity not conventionally truncated, could explain it, it is classified as **rounding-sensitive/indeterminate**; a double-rounding path supported by quantities and calculation steps in the article instead establishes compatibility. Each candidate is therefore classified as (i) a confirmed finding, (ii) rounding-compatible and so not a finding, or (iii) rounding-sensitive/indeterminate. Only (i) contributes to the primary outcome; (iii) is reported separately as an exploratory outcome.

*Statistical recomputation.* Discrepancies detectable only by recomputing statistics from reported quantities (e.g., recalculating a p-value from a test statistic and degrees of freedom) are outside the definition. Checking that a confidence interval is symmetric about its point estimate is deterministic arithmetic, not recomputation: for a ratio (e.g., an odds, risk or hazard ratio) the estimate divided by the lower limit equals the upper limit divided by the estimate, and for a difference or a mean the estimate lies midway between the limits, each within the displayed precision. This check does not apply where the stated method gives an asymmetric interval (e.g., bootstrap or exact methods), or to intervals that are ordinarily asymmetric, such as those for a single proportion or a median.

*Graphical estimation.* A value not printed in the article may not be reconstructed from the geometry of a graphic: not from the position of a plotted point relative to axis ticks, from bar height, from a box and its boundaries, or from an error bar and the axis scale. Values printed in a figure, caption, or legend remain eligible, as do symbols defined there; a defined significance symbol may be checked against a reported p-value or confidence interval. Comparing a printed value against its own plotted position is permitted: a bar explicitly labelled 60% that terminates below the displayed 50% tick is a confirmed finding, since no value has to be assigned to the bar. The same applies when the value is printed elsewhere in the article, or follows by deterministic calculation from values printed there, and the plotted element and that value lie on opposite sides of a displayed tick. Only the ticks drawn on the axis are used, with no comparison against a position between two ticks; an element that a tick line passes through is taken to lie at that tick, and is confirmed only where the value lies clearly beyond it. Where the plotted position is too imprecise to establish a contradiction without estimating the underlying value, the candidate will not be confirmed.

**Severity grading.** Each confirmed finding in the internal-reporting-discrepancy and graphical-error domains will be graded on a binary scale. A confirmed citation error is graded major when the source the entry describes cannot be identified from the entry as printed, and minor otherwise; a non-existent reference is always major, and so is an in-text citation that points to no entry, since the source cited cannot be reached from it. An in-text citation that points to the wrong entry is major only when the entry it was meant to cite cannot be identified in the reference list, either from the work the text names or as an otherwise uncited entry at that place in the citation order. Confirmed spin is not graded.

- **Minor:** under either of the conflicting candidate statements, the direction, statistical interpretation, and stated conclusions of the article are unchanged.

- **Major:** under at least one of the conflicting candidate statements, the direction or statistical interpretation of a reported result, or a conclusion stated in the article or abstract, could change.

**Adjudication procedure.** Except where a large language model decides it, as set out below, each pooled flag will be assessed by two of the study raters (HS, [initials to be added]), blinded to which model(s), condition(s), run(s), and route(s) produced it. In stage 1 the second rater verified the first rater's judgement, and from stage 2 part of the flags are decided by a large language model, as set out below. Adjudication will be performed against the version-of-record PDF, not the Adobe extraction or another transformed representation. For a flag generated in the input-format sub-analysis (Section 2.2), raters will additionally inspect the original PMC XML with its linked tables and figures, to determine whether the candidate arose from the XML representation. A discrepancy present only because the XML, extraction, parsing, OCR, or another format conversion differs from the version-of-record PDF will be recorded as an input-processing or representation error, not as a finding in the source article. Each flag will first be classified as a confirmed finding, rounding-sensitive/indeterminate, or not a finding; a standardized rejection-reason field will separately identify extraction, parsing, OCR, and representation errors, and flags resting on a trial protocol, statistical analysis plan, or record of amendments that was not removed under Section 2.3; such flags are not findings. Confirmed findings in the internal-reporting-discrepancy and graphical-error domains will then be graded as minor or major. Spin is adjudicated once per article as present or absent, and is not graded. Disagreements will be resolved through discussion; if consensus cannot be reached, a third rater (YK or KA) will make the final determination. No inter-rater kappa statistic is planned.

**Use of a large language model in adjudication, stage 1 (recorded 16 December 2026).** The candidate findings of stage 1 (3,760 groups of flags not matching a previously reported error) were more than two raters could adjudicate unaided, and from 2 November 2026 the following assistance, all produced by Claude models (Anthropic) and shown to rater 1 only, was used. *Drafting*: for each candidate, the sites were drafted from the quotations in its flags that the PDF text layer contains; a neutral note of what the flags claim was drafted by Claude Haiku 5.5; candidates that might describe the same discrepancy, flags that raised more than one discrepancy, and reference entries whose extracted text differed from the PDF were marked, with a proposed regrouping. *Pre-read*: each candidate outside Domain C was read by Claude Opus 5.5 (effort extra high) with the article bundle or, for Domain D, the reference list with the retrieved records, given the domain definitions and the adjudication rules agreed by the raters, and blinded to which model, condition and run produced a flag; it was labelled likely correct, likely wrong or cannot tell, with a conclusion for each discrepancy the flags raise. Domain C was excluded from the labels, since on the articles already adjudicated free of spin the pre-read accepted the claim of spin in 33 of 36. A random sample stratified by domain, of 100 candidates labelled likely wrong and 50 labelled likely correct, was adjudicated with the label withheld. *Draft decisions*: the same model then drafted, for each candidate outside Domain C, a decision, taxonomy category, note and sites, with a confidence from 0.5 to 1.0 and the severity left at minor; after calibration against 802 records rater 1 had already decided, rater 1 could enter a draft as their own decision, either one at a time after reading it against the PDF or, for drafts of confidence 0.85 or more, by approving them from a list, and assigned severity by hand. For Domain C, the model drafted per article the primary outcomes, their significance and the assessability (Appendix 3), and up to four candidate categories of spin, without a decision. In the event every candidate was adjudicated, none being set aside by the pre-read. Rater 2 saw no label, conclusion, draft or confidence; from 17 November 2026, rater 2 verified rater 1's judgement of each pipeline flag, seeing rater 1's decision, severity, reason and note (where rater 1 had entered a draft, the note in the model's wording), rather than assessing it independently, as for the previously reported errors. The numbers of decisions entered from drafts, by route, are reported with the results of the blind sample.

**Decision by a large language model, from stage 2.** From stage 2, each flag outside Domain C is first judged three times by Claude Opus 5.5 (effort extra high), given the article bundle, the domain definitions, the taxonomy and the adjudication rules agreed by the raters, and blinded to which model, condition, route and run produced it. Where all three runs reach the same decision, each with a stated confidence of at least 0.8, that decision, whether a confirmed finding or not a finding, is taken as the adjudication; rater 1 assigns the severity of each finding so decided, and 50 of the flags so decided, drawn at random, are checked by rater 1, the result being reported without changing the rule. Every other flag, and every flag in Domain C, is adjudicated by the raters as in stage 1, rater 1 seeing the model's draft and rater 2 seeing none of the model's output and verifying rater 1's judgement. The rule and threshold were fixed before stage 2 against the final decisions of stage 1: on all 459 flags outside Domain C of 20 articles drawn at random, the model decided 165 (36%), of which 4 differed from the final decision as to whether the flag was a finding and none was a finding lost; the same check with the adjudication rules and prompt as used in stage 2 met the criterion set before it (no more than 3% of the flags decided differing, and no more than 1% of findings lost): the model decided 164, of which 4 differed and none was a finding lost. The numbers of flags decided by the model and by the raters are reported separately, by domain.

**Defects noticed outside the flagged set.** A rater who notices a defect while adjudicating a different flag will record it as a finding in its own right, adjudicate it by the same procedure, and mark its provenance as identified by human review rather than by a detection run. Such findings contribute to the primary outcome. Their number will be reported separately, by domain, so that the figure obtained from pipeline-detected findings alone remains recoverable. Raters will not read articles in full in search of further defects; the intent is only that a defect seen in passing is not discarded.

**Spin assessability.** In the main study, whether an article is assessable for spin (Appendix 3) will be judged for every article, not only for those carrying a spin flag, because it defines the denominator of the spin outcome (Section 2.6). The detection runs report the primary outcome, the sentence that identifies it, and whether each primary outcome is statistically significant (Appendix 2), and these reports serve as an aid. One rater will apply the rule of Appendix 3 against the version-of-record PDF, recording the primary outcome, the sentence that identifies it, and the significance of each primary outcome, and will judge the article assessable in full, assessable in part, or not assessable; a second rater will verify that judgement, with disagreements resolved as for flags. In stages 1 and 2, where no proportion of articles with spin is estimated, assessability will be judged only for articles carrying a previously reported spin error or a spin flag.

### 2.5 Index test

To detect within-article reporting defects (Section 2.4), a detection pipeline is assembled from several large language models, each applied to every article under a set of varied conditions, with all of their output pooled as a union. Its components are specified in this section and are fixed before the main study by the development stages below.

The primary detection pipeline will consist of three LLMs:

- GPT-6.1 (sol; OpenAI)

- Claude Opus 5.5 (Anthropic)

- An open-weight vision-language model selected by the rule below (DeepSeek V4.1 Flash 1017; DeepSeek)

An open-weight model is included so that the pipeline can be re-executed with fixed model weights after proprietary model versions are deprecated, addressing reproducibility concerns. Because open-weight models change rapidly, the specific model is defined by rule rather than by name. Among the models that satisfy all of the following, the model is chosen by its detection performance during development, not by its rank on a public leaderboard, because the provisional choice made by leaderboard rank (Qwen3.8-27B) found few of the known errors on the development articles: weights permanently downloadable from a public repository under a licence permitting redistribution of derived annotations, such as Apache 2.0 or MIT; native vision-language capability, which is required both for the figure conditions below and for the graphical-error domain of the taxonomy (Section 2.4); a context window at least as long as the largest article bundle in the sample; and availability from at least two independent commercial inference providers, so that the study can be re-executed without self-hosting. Where candidates perform comparably, a model that can be run on a single accelerator will be preferred, because it can be re-executed by a reader without cluster infrastructure. Each candidate is run on one inference provider and quantization, fixed for all of its runs with fallback to other providers disabled, because the same open-weight model behaved differently across providers during development. Stability across repeated runs counts alongside the number of known errors found, because a model whose output is sometimes empty or truncated cannot be evaluated or re-executed reliably. The candidates compared, their providers, their results, and the date of selection are recorded and reported. On this basis DeepSeek V4.1 Flash 1017 (MIT licence), served by a single fixed provider, was selected on 27 October 2026: it gave consistent results across three repeated runs, whereas the candidate with the highest single-run yield returned empty output on some runs.

#### Conditions to be varied.

The conditions below will be varied and reported. The list is a prespecified starting set rather than a closed one: further conditions may be introduced during development, and every condition tried will be reported with its retention decision.

1. Prompt wording — alternative formulations of the prompts, differing in how the domains are framed and in how the model is instructed to search. Candidate formulations are developed during the staged plan and are subject to the same retention rule as the other conditions, so more than one may be carried into the main study.

1. Reasoning effort — compared during development from the lowest to the highest setting each model offers, and fixed at high for all models from stage 1: lower settings found fewer known errors for most models (Claude Opus 5.5 found 19 of the 58 known errors on the development articles at low effort and 47 at high), and settings above high increased cost, running time, and the number of incomplete outputs, with gains that were not consistent across models. The comparison is reported.

1. Code execution — with and without access to a calculator tool. Where enabled, the tool is a local calculator, rather than a general code-execution sandbox, so that the same tool is available to every model and route: it evaluates arithmetic expressions in numbers, rounds a value, and gives the interval a printed value could have been rounded from, and every call to it is logged. It is available for arithmetic on quantities explicitly reported in the article: percentages against their numerator and denominator, subcomponents against a stated total, a point estimate against its own interval, and the interval arithmetic required to apply the rounding tolerance. Statistical recomputation remains outside the definition (Section 2.4).

1. Page images — the article bundle alone versus the bundle together with an image of every page of the article.

1. Input granularity — the whole article in a single call versus section-by-section calls with a final cross-referencing pass.

1. Supplement handling — main text and supplementary materials together versus processed separately with a cross-referencing pass.

1. Figure handling — an extracted figure image supplied directly to a multimodal model versus the same image supplied together with a machine-generated OCR transcript. In both conditions, checking is limited to values, labels, and symbols explicitly printed in the figure, caption, or legend, and to the position of plotted elements relative to the displayed axes. A printed value, or one calculated from printed values, may be checked against a plotted element when a displayed tick separates the two; a value that is not printed may not be reconstructed from graphical geometry (Section 2.4).

1. Repetition — model output varies between runs, so each condition will be run three times per article.

#### Procedures that build on earlier runs.

Two procedures use the output of earlier runs, so, unlike the conditions above, they cannot be assembled after the fact from independent runs. Each is compared, as a candidate structure of the pipeline, with three independent runs using the same number of calls:

- **Sequential search.** A model is run once and then twice more, each time given the internal-reporting-discrepancy and graphical-error flags of its earlier passes and asked only for discrepancies they missed.

- **Cross-model search.** After the first run of every model, each model is given the flags of the other models and asked only for discrepancies they missed. For a divided article, a model is given the flags that the other models reported on the same part or on the index. Where the image limit divided such a call further for one model, the flags from all of its divisions are given together, and each division is given all the flags from the undivided call. The search of a bundle begins only when the first runs of both other models on it are complete.

Neither procedure tells a model whether an earlier flag was correct or why a further search is requested.

#### Articles exceeding the input limit.

An article too large to be examined in one call is divided, applying the input-granularity and supplement-handling conditions above to such articles only. An article is divided when the input of its largest call, the bundle with an image of every page, is estimated at more than 250,000 tokens (its characters divided by 3.2, plus the tokens of each image). This is half the smallest context window among the models and routes used, which leaves room for an agent's turns and for its output. A call is also divided in this way, for that model and condition only, when its images exceed the number the model's provider accepts in one request; the supplementary materials are then divided into the fewest parts that bring each call within that number. In stage 2 this applied to one article under the page-image condition for the open-weight model, whose provider accepted 120 images in a request and whose bundle with page images carried 127. When the call over this limit is the index, its text is kept whole in every call and its figure images are divided between the calls. In two articles, the symbols of risk-of-bias tables had been extracted as 291 separate images; these are left out of the calls over the limit, since the images of the tables show every symbol. The supplementary materials of such an article are divided at page boundaries into consecutive parts, each estimated, together with the main article, at no more than 200,000 tokens; since no table in a bundle crosses a page boundary, no table is divided. A spreadsheet file has no pages and is not cut; a part that holds one spreadsheet file may reach 250,000 tokens together with the main article. Each part is examined in a call that also contains the whole main article, so that a discrepancy between the main article and any part can be found. One further call examines the main article with an index of the supplementary materials, to find discrepancies between parts. The index is generated by the pipeline, not by a model. It keeps the headings, captions, footnotes, and running text, the first two rows and any total rows of each table, and the figure images. It replaces the other rows of a table by a line giving their number, and each numbered list by a line giving the range and count of its numbers and any numbers missing or repeated; these lines are marked as generated by the pipeline and not part of the article. For one article, whose 619-page supplement gave an index of about 600,000 tokens, the index is reduced further. The reference lists of included and excluded studies, the eligibility criteria of each study, and the convergence plots are replaced by their headings and marked lines stating what was left out, and figure images with a short side under 100 pixels, mostly fragments of forest plots, are omitted. All of this material remains in the parts. This was decided from the size and type of the material, before the article was submitted to any model. Every condition for Domains A to C is applied to each part and to the index call, with the same number of runs; the call for Domain D is not divided. The prompts are unchanged; one sentence added to the description at the head of each bundle states which part it contains or that it is an index. Flags from the parts and the index call are pooled with those of the article, and the part each came from is recorded. Whether dividing an article loses findings is checked in stage 2 on one article within the limit, run whole and divided into two parts, once for each model under the base condition. That check showed no systematic loss of flags from division, and the rule was fixed as stated here on 22 December 2026, before any article of the main sample was processed. The number of articles divided and the calls made for them are reported. On 23 December 2026, after the main-study runs had started, an error was found in the program that makes the index: blank lines between table rows were counted as rows, so that for most tables the index kept only the first row and gave about twice the true number of rows. The program was corrected, and the index calls already made in the main study (41 calls) were discarded and made again; their outputs had not been read. The stage 2 index calls made before the correction were kept.

#### Prompt.

The prompt operationalizes the construct defined in Section 2.4: it states the definition of a within-article reporting defect in each of the four domains, mirrors the conditions that are not counted as a finding so that models do not generate flags that adjudication would systematically reject, enumerates the locations where the same quantity or the same attribute is reported more than once in a medical research article, and specifies a structured output that allows each flag to be located and adjudicated. Each article is examined in two calls with separate prompts: one for internal reporting discrepancies, graphical errors, and spin, supplied with the article bundle, and one for citation errors, supplied with the reference entries and their retrieved records only (Section 2.3). The two were separated during development: supplying the bibliographic records with the article lengthened the input by up to 2.2 times, and checking an entry against an external record is a different task from finding statements within an article that cannot all be true. Each call also records what the model checked: in the article call, every section, table, figure, and supplementary document, with whether it was examined in full and, if not, why; in the citation call, any entry with a retrieved record that was not compared with it. A model may not report a domain as having no findings, or describe its check as complete, while it records any item as unchecked. Where the model opens the images itself through a tool, the log of which images it opened is kept independently of its own account. The full text of both prompts is given in **Appendix 2** and is also held as versioned files in the study repository. Candidate formulations will be developed during development and compared as a varied condition. The prompt for Domains A to C was frozen on 22 December 2026 and is tagged in the repository as `main-study-prompt-a-c-v1` (SHA-256 beginning 952737a93cb7); the prompt for Domain D will be frozen and tagged in the same way before its first call on the main sample.

#### Flag pooling and deduplication.

Flags produced by all runs, models, and evaluated conditions will be pooled as a union. Each flag will receive a flag ID and will retain the quoted values or statements, their locations, the relationship being checked, the domain, and the model and run that produced it.

The counting unit differs by domain. For internal reporting discrepancies, the counting unit is a single disagreement: the set of occurrences reporting the same quantity, or asserting the same attribute, that do not agree with one another, however many locations they span. The set is established at adjudication against the version-of-record PDF. A value mistyped once but repeated in the abstract, the main text and a table is one finding at three locations, not three findings, and the locations are recorded against it. Two flags are duplicates when they concern the same disagreement, whatever subset of its locations each cites. Counting this way keeps the number of findings a property of the article rather than of how often it repeats a quantity, and a pairwise count can be derived from the recorded locations where one is wanted; the reverse derivation is not possible. For graphical errors, the unit is an error determinable from a single graphic. For spin, the unit is the article: any spin flag from any model, condition, or run places the article in the pooled union, without counting or deduplication. For citation errors, the unit is the reference entry. Duplicates in the counted domains will be merged into a single flag, recording which models, conditions, and runs produced it, and the union of the locations they cite. The original flags are retained unchanged, each linked to the merged flag, so that the locations cited by every run remain recoverable. A configuration that flags a discrepancy at one of its locations and a configuration that flags it at all of them contribute the same finding; the difference between them is preserved in the retained original flags and is reported in Section 2.6. Deduplication will be performed by one investigator before adjudication; uncertain cases will be retained as separate flags and resolved during adjudication. Adjudication results and rejection reasons will be stored against the flag ID.

#### Pipeline development.

Conditions will be compared during development: detection yield, flag counts, precision, and LLM API cost (Section 2.6) will be tabulated per condition. A condition that contributes confirmed findings found by no other condition will be retained for the main study; a condition that contributes none will be dropped. The per-condition tabulation and the retention decision for every condition, including those dropped, will be reported.

The pipeline will be developed in two stages before the main study. Stage 1 uses an externally assembled benchmark of articles with previously reported errors; stage 2 uses articles drawn from the study's own sampling frame.

**Stage 1: benchmark development (124 articles).** We have assembled a benchmark of 124 published articles in which errors have already been reported in the peer-reviewed literature, together with 136 item-level error records drawn from those reports. Of the 125 articles and 140 records first assembled, one article not published in English was removed with its record, and three records were removed whose only source was a publisher correction notice: correction notices are not used as sources, because the version of record now distributed incorporates the correction, so the error a notice reports is no longer present in the PDF the pipeline examines. In the domains assigned by the source reports, the benchmark spans three of the four domains: 84 records of internal reporting discrepancies, 38 of spin, and 14 of graphical errors. Each record is reassessed against the definitions of Section 2.4, which may move it to another domain; after reassessment, the benchmark comprises 92 internal reporting discrepancies, 37 spin, 6 graphical errors, and 1 other within-article concern. On adjudication, in which each first-rater judgement was verified by a second rater, 106 records were confirmed (74 internal reporting discrepancies and 32 spin), 27 were not confirmed, and 3 were classified as rounding-sensitive/indeterminate. No benchmark record is a citation error, so recall in that domain cannot be developed against previously reported cases; citation errors confirmed during stage 1 will be added to the benchmark as records discovered in this study. No previously reported graphical error was confirmed on adjudication, so recall in that domain likewise cannot be developed against previously reported cases; graphical errors confirmed during stage 1 will be added to the benchmark as records discovered in this study. Its sources include the abstract-versus-full-text assessment of Kamel and El-Sobky [@Kamel2023], the DAMASCENE within-report discrepancy catalogue [@Nowbar2014], the data-extraction discrepancies of Puljak et al. [@Puljak2020], and the 30 reports selected as containing spin in the abstract conclusion for the SPIIN trial [@Boutron2014]. The full list, with the source that reported each error, is released as described in Section 2.11 and identified in Appendix 4.

Before stage 1, models, settings, and conditions were screened on six benchmark articles carrying 58 confirmed records. A setting was dropped there only for a technical failure that could not be fixed, or when it found at least ten fewer known errors than the base setting and none that the base setting missed, judged on at least two runs; the other conditions are carried into stage 1. Model tiers and settings not carried forward for cost or access, rather than by that rule, are reported as outside the scope of stage 1; cheaper tiers are evaluated in Section 2.6.

In stage 1 the frontier models are run through the vendors' command-line agents in non-interactive mode (Codex for GPT-6.1 and Claude Code for Claude Opus 5.5), with their tools restricted to reading the supplied files and, under the calculator condition, the calculator; the open-weight model is run through its provider's API. A result obtained through a command-line agent reflects the model together with its agent, so the stage 2 articles are also run through the APIs to check that the results agree, and the route used in the main study will be fixed and reported before it begins. The check uses 19 of the 20 stage 2 articles, leaving out for its cost the one article divided as above. Five of them, three from Stratum 1 and two from Stratum 2, are drawn at random (seed 20261216) and run first; the other 14 follow if at least 95% of these calls return a readable report, any failure has a known cause that can be fixed, and the cost per article projects the 19 articles within the budget set for the check. A call that fails for a cause that is then fixed is made again, as is any call whose input depended on it, such as a cross-model search made while another model's first run had failed; the failures, their causes, and the calls made again are reported. On this route the frontier models are called through OpenRouter, each served only by its own vendor, with the same prompts, conditions, number of runs, reasoning effort, and output limit as the open-weight model. The open-weight model's runs are shared by the two routes, except for the cross-model search, whose input differs by route and which is therefore run again. Claude Opus 5.5 does not accept a required tool call while reasoning, so under the calculator condition it is left to choose whether to call a tool, and is asked to submit its report if it answers without doing so. Images are supplied as each route supplies them: Claude Code opens them through a tool, while Codex and the APIs attach them to the request. Claude's API does not accept, in a request carrying more than 20 images, an image more than 3,000 pixels on a side; for Claude on the API such an image is reduced to 3,000 pixels on its longer side, which in stage 2 affected seven images of three articles. The flags of both routes are pooled for adjudication, so that a discrepancy flagged through both is adjudicated once. The routes are compared on the union of each route's flags over all conditions and runs, overall and for each frontier model. They are taken to agree when the confirmed findings found through only one route make up no more than 5% of the confirmed findings of both routes together, in each direction, and the number of flagged candidates per article differs between routes by a ratio between 0.8 and 1.25; where there are too few confirmed findings for these proportions to be stable, each finding found through one route only is examined for a systematic cause. If the routes do not agree, the main study is still run through the command-line agents for the frontier models, because the conditions retained in stage 1 were judged on that route and running the main sample through the APIs would exceed the budget, and the size and nature of the difference are reported.

The pipeline will be run on these articles under every condition, and every flag will be adjudicated as in Section 2.4, including flags that do not correspond to a previously reported error. Each error already reported in the source literature will be checked against the version-of-record PDF by one rater (HS), and that judgement verified by a second rater; disagreements will be resolved through discussion and, if consensus cannot be reached, by a third rater (YK or KA). To make this check tractable, the locations and verbatim text of the values or statements a reported error involves, any arithmetic needed to assess it, and a candidate taxonomy category will be drafted with the assistance of a large language model (Claude, Anthropic). A drafted quotation is kept only if it matches the text of the PDF. The rater verifies every draft against the version-of-record PDF and alone makes the decision, assigns the category, and grades severity; no decision is drafted. Confirmed findings of this kind are expected, since most source reports examined only one domain or one part of the article. They will be added to the benchmark as additional item-level records, marked as discovered in this study rather than reported in the source literature, so that the benchmark used for the retention decision and for the configuration evaluation of Section 2.6 reflects everything confirmed to be present. The number of records added in this way will be reported, by domain. Candidates that are not confirmed will be categorized as rounding-compatible, rounding-sensitive/indeterminate, unit conversion, omission misread as a discrepancy, misread table structure, apparent discrepancy reconciled elsewhere in the article, reported error not present in the version of record, out-of-scope document, or other, and this classification will inform refinement of the prompt's exclusion clauses. Because the candidates outnumbered what two raters could adjudicate unaided, rater 1 was assisted by a large language model, and the second rater verified rater 1's judgement (Section 2.4).

All 124 articles are used for development, with no subset held out, so performance measured on this benchmark is **not reported as an estimate of pipeline accuracy**. Two further properties would make such an estimate unsafe in any case: every article was selected because an error had already been found in it, so the prevalence of findings far exceeds that of the study population; and several source reports are public together with their labels, including the SPIIN supplement and the DAMASCENE dataset, so contamination of model training data cannot be excluded. Clean estimates come only from stage 2 and the main study.

**Stage 2: pilot in the study population (20 articles).** The benchmark articles are error-enriched and predate the sampling frame, so configurations retained in stage 1 will be re-checked against the study's own population. This stage also gives the only estimate of flags per article at the prevalence of the study population, on which the feasibility of the planned adjudication depends. The retained conditions (Section 2.5) will be applied to the 10 articles per stratum set aside at sampling (Section 2.2), which are drawn by the same procedure as the main sample and excluded from it. Stage 2 will fix, before the main study, except as stated in the next paragraph: (i) which conditions are retained; (ii) the final prompts; (iii) the final deduplication rule; and (iv) promotion of recurring types from the residual "other" categories of Appendix 3 to named taxonomy categories.

**Start of the main-study runs for Domains A to C (amendment of 22 December 2026).** The usage limits of the command-line agents spread the detection runs of the main study over several weeks. The runs for Domains A to C therefore begin before the adjudication of stage 2 is complete, once every component they use has been fixed. When this was decided, the first rater had adjudicated all stage 2 flags not decided by the model, the second rater had verified 134 of 580 of these, and no article of the main sample had been converted, extracted, or submitted to a model. The components fixed by this amendment are the three models; reasoning effort (high); the base, calculator, and page-image conditions, each run three times per model; the sequential and cross-model searches; the prompt for Domains A to C (Appendix 2); the preparation of the input (Section 2.3); the rule for dividing articles; and the routes, which are the vendors' command-line agents for the two frontier models and the provider's API for the open-weight model. All models and conditions evaluated in stage 1 are retained under the rule above: on the final stage 1 adjudication, each model contributed at least 80 confirmed findings, and each condition at least 18, that no other model or condition, respectively, had found.

The runs are made in draw order within each stratum. Until the adjudication of stage 2 is complete, no flag from the main sample is read, tabulated, or compared by the investigators; the outputs are checked only by program, for failed calls, unreadable reports, and incomplete coverage. The call for Domain D, the deduplication rule, any promotion of recurring types to named taxonomy categories, which are assigned at adjudication and do not change the prompt, and the decision of flags by the model (Section 2.4) await the completion of stage 2 and are fixed before they are applied to the main sample. If stage 2 leads to a condition being dropped, that decision rests on stage 1 and stage 2 data alone, and the runs already made under it are excluded from the pipeline and reported. If it leads to a change in the prompt for Domains A to C or in another component fixed here, the runs affected are discarded and made again for every article, and the change, its reason, and the number of runs discarded are reported.

**The main study.** The retained conditions are applied to all sampled articles as described in Sections 2.3 to 2.6.

Articles and adjudications from stages 1 and 2 will not contribute to the primary estimates. The adjudicated findings assembled in stage 1 will be reported separately and released with the benchmark (Section 2.11).

### 2.6 Low-cost configuration evaluation

Each lower-cost configuration is an index test, evaluated against the confirmed findings of the full pipeline (Sections 2.4–2.5), which serve as the reference standard for this comparison. The comparison is run on a random subsample of the main sample, 25 articles per stratum and 50 in total, drawn after the main-study run so that the full pipeline has already been applied to them; restricting it to a subsample bounds the cost of running many configurations and of adjudicating the flags they add. The configurations evaluated include at minimum:

- the open-weight model alone, at a single run and at three runs;

- each frontier model alone, single run;

- smaller or cheaper model tiers of the frontier vendors, single and multiple runs;

- unions and intersections across the cheaper configurations.

The open-weight configuration is listed first because it is the only one a reader can re-execute with fixed weights after proprietary model versions are deprecated (Section 2.5).

A configuration that can be assembled from runs already executed for the full pipeline, such as a single frontier model at a single run or the open-weight model at three runs, is defined as that set of runs and is not executed again; its flags and token use are those of the runs it comprises. Only configurations using models outside the full pipeline, such as cheaper model tiers, are executed anew on the subsample.

Flags raised by a low-cost configuration that the full pipeline did not raise will be adjudicated by the procedure of Section 2.4, and any confirmed finding among them will be added to the reference standard before sensitivity is calculated for every configuration.

The unit of sensitivity differs by domain, following the counting rule in Section 2.5. Each confirmed finding in the internal-reporting-discrepancy, graphical-error and citation-error domains contributes one unit. For spin, each article that meets the assessability condition and carries confirmed spin contributes one unit, which a configuration recalls by flagging spin in that article. The denominator of overall sensitivity is therefore the number of confirmed findings in the three counted domains plus the number of articles with confirmed spin.

Sensitivity is reported in two forms. Under the **lenient** definition a configuration recalls an internal reporting discrepancy when it flags it at any of the locations recorded for that finding; under the **strict** definition it must flag every recorded location. The lenient figure is the primary one, because it measures whether the defect would be brought to a reader’s attention at all; the strict figure is reported alongside and measures completeness of localisation. The two coincide for the other three domains, whose findings occupy a single location.

For each configuration we will report sensitivity against the reference standard, overall and by domain, precision (percentage of the configuration’s flags that are confirmed), and LLM API cost per article calculated from input and output token use at the price actually applied on the execution date, including any batch discount and any billed call that was retried. Adobe extraction charges, code-execution charges, local or self-hosted compute costs, and human time are excluded from this metric. Input and output token counts will be reported separately; a model run without a token-based price will have its monetary cost reported as not applicable. Configurations will be compared as a sensitivity–LLM-API-cost trade-off. A configuration is classified adequate when the lower bound of the 95% interval for its overall sensitivity is at least 0.8, inadequate when the upper bound falls below 0.8, and indeterminate when the interval spans 0.8. No per-domain threshold and no precision threshold are set. Because overall sensitivity depends on the domain composition of the reference standard, it will be interpreted alongside the per-domain figures rather than on its own.

### 2.7 Outcomes of the descriptive analysis

**Primary outcome.** The percentage of articles containing at least one within-article reporting defect confirmed on adjudication (Section 2.4), in any of the four domains, reported per stratum. Almost all such findings will have been detected by the pipeline; the few identified by a rater in passing are included and are also counted separately.

**Secondary outcomes.** The percentage of articles with at least one confirmed finding in each domain separately, with spin reported over the articles that meet its assessability condition, including those assessable only in part, whose number is reported and which are excluded in a sensitivity analysis; the percentage of confirmed findings graded major; the number of confirmed findings per article in the three counted domains, summarized as the median and interquartile range; the distribution by location (within main text, between main text and supplementary materials, within supplementary materials); the distribution by taxonomy category; the number of rounding-sensitive/indeterminate candidates; and, for citation errors, the per-article proportion of checked reference entries carrying a confirmed defect — the number of such entries divided by the number of entries checked in that article — summarized across articles as the median and interquartile range, with the proportion of entries not checkable reported alongside; the proportion of entries carrying a PubMed identifier or a digital object identifier is reported for each stratum, as is the number of entries checked by each route (identifier, citation matcher, title search), and the proportion is also computed, as a sensitivity analysis, over the entries checked by identifier alone.

### 2.8 Statistical analysis

Proportions whose denominator is an article — the primary outcome and the percentages by domain — will be reported per stratum with 95% Wilson score intervals, which have better coverage than the Wald interval at proportions near 0 or 1. Each stratum is sampled at random from a frame far larger than the sample, so no finite population correction is applied. The primary outcome remains an observed lower-bound frequency rather than an estimate corrected for defects the pipeline missed; its interval covers sampling error only and not the incompleteness of detection.

Several quantities have a finding or a flag, not an article, as their denominator, and these are clustered within articles: an article carrying five confirmed findings contributes five correlated observations. Intervals for them will therefore be obtained by a nonparametric bootstrap that resamples articles with replacement, with 2000 replicates, reported as percentile intervals. This applies to the percentage of confirmed findings graded major, to the sensitivity and precision of each detection configuration (Section 2.6), and to the per-article proportion of reference entries carrying a confirmed citation error.

Detection configurations will be compared as paired differences computed on the same articles, with intervals from the same article-level bootstrap. Medians and interquartile ranges are descriptive summaries and will be reported without intervals. No interval will be adjusted for multiplicity; all are interpreted descriptively rather than as hypothesis tests.

The input-format sub-analysis introduced in Section 2.2 will compare detection performance between the publisher PDF and the PMC XML of the same 30 Stratum 2 articles, to quantify the effect of input format. Flags arising only from the XML representation are identified during adjudication (Section 2.4) and are reported separately from findings in the source article.

### 2.9 Dissemination of findings

Authors and editorial offices will not be contacted about individual confirmed findings. The study estimates how often such findings occur and how well they can be detected automatically; it is not a correction exercise, and notification at this scale would introduce an uncontrolled co-intervention part-way through data collection.

Findings will be disseminated in aggregate through the study manuscript and, at item level, through the annotated benchmark described in Section 2.11, which identifies each article by digital object identifier.

The study analyses published documents only, involves no human participants or personal data, and does not require research ethics review.

### 2.10 Technical implementation

- **Input processing:** version-of-record PDFs (Strata 1 and 2) will be processed once through the Adobe PDF Extract API, following the previously established pipeline [@Kataoka2026]. The canonical bundle will include structured JSON, table data in CSV format with corresponding PNG renditions, recoverable links between table-footnote markers and footnote text, extracted figure images, captions, surrounding text, reading order, and page coordinates; PMC XML will be retrieved from the PMC Cloud Service, which replaced the NCBI OA web service in August 2026, only for the Stratum 2 input-format sub-analysis, in the same PMC version as the PDF where the PDF was obtained from PMC, together with the figure images and supplementary files it references, and supplied directly, with its native structure and links to tables and figures preserved, without first converting it to PDF or passing it through the Adobe extraction pipeline. The XML input is given the same supplementary materials as the PDF input of the same article, so that those removed under Section 2.3, or not collected, are excluded from it too, and the two inputs differ only in format. The version-of-record PDF remains the canonical source for source-level adjudication.

- **Bibliographic verification:** reference entries will be resolved, or matched as printed, through the NCBI E-utilities (including ECitMatch), the Crossref REST API, and the OpenAlex API. Retrieved records, the route by which each was obtained, the query date, and the API versions will be stored with the canonical bundle so that the comparison can be re-executed.

- **Languages/libraries:** Python (pydantic, typer, pandas, numpy, scikit-learn, httpx).

- **Model access and execution:** all runs will be executed programmatically from Python scripts, not through interactive chat interfaces: through the vendors' command-line agents in non-interactive mode or through the APIs, as set out in Section 2.5. The calculator is a local tool supplied in the same form on every route, as a Model Context Protocol server to the command-line agents and through function calling on the APIs, and is enabled or disabled according to the assigned condition. All requests, responses, tool invocations, model versions, inference providers, parameters, timestamps, and token counts will be logged.

### 2.11 Data and code availability

- **Stratum 2 benchmark:** full texts (CC BY / CC0) with item-level annotations of all adjudicated flags will be publicly released. A randomly selected subset of 30 articles will be withheld from public release and retained privately, to permit future contamination-controlled evaluation of models trained after the benchmark’s publication.

- **Stratum 1:** an annotation-only layer (DOI, location, conflicting values, adjudication, severity) will be released; full texts cannot be redistributed.

- **Development benchmark:** the 124-article benchmark and the findings adjudicated on it in stage 1 (Section 2.5) will be released as an annotation layer keyed to PubMed identifiers and digital object identifiers, recording for each item the domain, taxonomy category, and the published report in which the error was originally described. Full-text PDFs will not be redistributed, because many of the articles are subscription content.

- **Detection logs:** tables of runs, flags (including flags not confirmed), configurations, and the prices applied will be released with the study manuscript, so that sensitivity, precision, and cost can be recomputed. Raw model requests and responses will not be released.

- **Code:** the full pipeline, prompts, merging rules, and analysis code will be released in a public repository.

---

# Appendices

Appendices 1 to 3 are reproduced below. Appendix 4 is held as a separate file in the study repository, for the reasons given there.

## Appendix 1. PubMed search strategies

Both strategies will be executed through the NCBI E-utilities `esearch` endpoint against PubMed. The date of execution and the number of records retrieved will be recorded. Two terms were brought up to date before the searches were first run, because PubMed no longer recognises their earlier forms: the publication type Retraction of Publication, now Retraction Notice (under the earlier name the term is dropped from the search without effect), and the PMC Open Access filter, now "pubmed pmc open access"[filter] (under the earlier name the search retrieves no records).

**Stratum 1 (top-ranked journals).**

```text
("Lancet"[jour]
OR "N Engl J Med"[jour]
OR "JAMA"[jour]
OR "BMJ"[jour]
OR "Mil Med Res"[jour]
OR "JAMA Intern Med"[jour]
OR "Lancet Digit Health"[jour]
OR "Ann Intern Med"[jour]
OR "EClinicalMedicine"[jour]
OR "J Transl Int Med"[jour]
)
AND 2025[dp]
AND english[lang]
NOT ("Case Reports"[pt] OR Letter[pt] OR Comment[pt] OR Editorial[pt]
     OR (Review[pt] NOT systematic[sb]) OR News[pt]
     OR "Published Erratum"[pt] OR "Clinical Trial Protocol"[pt]
     OR "Retraction Notice"[pt] OR "Retracted Publication"[pt])
```

**Stratum 2 (open-access benchmark stratum).**

```text
2025[dp] AND medline[sb] AND "pubmed pmc open access"[filter] AND english[lang]
NOT ("Case Reports"[pt] OR Letter[pt] OR Comment[pt] OR Editorial[pt]
     OR (Review[pt] NOT systematic[sb]) OR News[pt]
     OR "Published Erratum"[pt] OR "Clinical Trial Protocol"[pt]
     OR "Retraction Notice"[pt] OR "Retracted Publication"[pt])
```

License status is not expressible as a PubMed query and is resolved after retrieval, as described in Section 2.2. The MeSH restriction of Stratum 2 (not Animals) is also applied after retrieval (Section 2.2).

## Appendix 2. Detection prompts

These are the prompts as of this amendment. Each article is examined in two calls: the first prompt is supplied with the article bundle and covers Domains A to C; the second is supplied with the reference entries and the records retrieved for them, and covers Domain D. The prompt for Domains A to C was frozen on 22 December 2026, before the main study; the wording of the prompt for Domain D may still be refined until stage 2 is complete and will be frozen before its first call on the main sample. The frozen versions are tagged in the study repository, which also holds this text as versioned files.

### Domains A to C

```text
You are checking a medical research article for defects that can be
established from the article itself. Use no other outside information.

Report findings in three domains.

DOMAIN A - INTERNAL REPORTING DISCREPANCIES
Statements anywhere in the article (abstract, main text, tables, figures,
or supplementary materials reporting results or methods) that cannot all be
true as reported: either two or more statements that contradict one another,
or a single statement that contradicts the definition of what it reports.

Numerical: contradictory values for the same quantity; a numerator and
denominator inconsistent with the reported percentage; a sum of
subcomponents inconsistent with the reported total; a point estimate lying
outside its own reported interval; a significance statement inconsistent
with the reported p-value or interval; a fractional count of an indivisible
unit; a value outside the defined range of a scale or proportion; a unit or
order-of-magnitude discrepancy for the same quantity; an unexplained change
in denominator between analyses; identical results reported for
contradictory sample sizes; contradictory results reported for identical
sample sizes.

Non-numerical: contradictory statements about the study design (randomised
or not, controlled or not, blinded or not), the recruitment period, the
eligibility criteria, the methods used (for example which databases were
searched, which reference standard or data set an analysis used, or how the
same analysis is described in the Methods and in the Results, including the
reason given for not performing it), a categorical attribute of the same
subject or group, or which outcome is designated primary. Compare table
entries with their own footnotes, and figure legends with the figures they
describe.

A discrepancy between a figure and the text or a table belongs to this
domain, not to Domain B.

DOMAIN B - GRAPHICAL ERRORS
Errors established from a graphic alone, without comparing it to the text or
tables: legend text contradicting axis labels; axis values that do not
correspond to the actual distance along the axis; a printed value that
contradicts its own plotted position; a plotted length or area not in
proportion to the underlying data; a scale that is interrupted or does not
follow a linear or logarithmic progression.

DOMAIN C - SPIN
Reporting that could distort the interpretation of the article's own
results.

Step 1. Identify the primary outcomes: every outcome that the article calls
primary or main anywhere, including outcomes named in a primary aim or
objective and a primary outcome that the article says was later changed; if
there is none, the outcome on which the sample size was calculated; if there
is none, the outcome named in the stated aim. If different places name
different primary outcomes, take all of them, but an outcome that the article
calls secondary is not made primary by a primary aim or objective alone. If
no primary or main result can be identified, report Domain C as "not
assessable" and give the reason.

Step 2. Decide how far the domain can be assessed. Count one outcome
measured at several prespecified time points as several primary outcomes,
even when the main analysis is a single test across time. A time point counts
separately only when the article reports its own result for it (a P value,
an interval, or a significance marker); otherwise use the overall result.
- Every primary outcome statistically significant: report Domain C as "not
  assessable" and give the reason.
- No primary outcome statistically significant: assess in full (Step 3).
- Some statistically significant and some not: assess in part (Step 4).

Step 3. Assess in full. Report spin as present or absent for the article as
a whole, with the supporting quotations. Do not enumerate or count separate
spin items. Spin includes: claiming equivalence or no difference from a
nonsignificant result; claiming efficacy without stating the nonsignificant
primary result; acknowledging the nonsignificant primary result but
emphasising the treatment's benefit or other significant results; focusing
on significant secondary outcomes, subgroup analyses, within-group
comparisons, or a modified analysis population; ruling out an adverse event
on a nonsignificant result; comparing against a group external to the study;
and concluding for a specific intervention that was not evaluated separately
from its class.

Step 4. Assess in part. For each primary outcome that is not statistically
significant, report spin as present if the article interprets it as showing
equivalence or no difference; asserts efficacy in the abstract or the
conclusions without stating that result there; or focuses on a statistically
significant subgroup analysis, within-group comparison, or modified analysis
population of that outcome. Also report spin as present if the article rules
out an adverse event on a nonsignificant result. Do not assess emphasis on
the treatment's benefit, on other significant results, or on secondary
outcomes. Reporting or emphasising a statistically significant primary
outcome, or such an analysis of it, is not spin. Report spin as present or
absent for the article as a whole, with the supporting quotations.

DO NOT FLAG
- Differences compatible under ordinary rounding based on the displayed
  precision. If ordinary rounding cannot reconcile the values but an
  undocumented double-rounding path could plausibly explain the discrepancy,
  report the item and label it `rounding_sensitive`; do not discard it.
- Issues requiring statistical recomputation from reported quantities (e.g.,
  recalculating a p-value from a test statistic and degrees of freedom).
  Deterministic checking is limited to addition, subtraction, multiplication,
  and division of quantities explicitly reported in the article.
- Disagreements with external sources or with your own knowledge. In
  particular, do not judge the risk of bias or the certainty of the evidence.
- Differences between the article and an appended trial protocol,
  statistical analysis plan, or record of amendments, if one is included.
  Planned and reported methods can differ legitimately. This applies only to
  such appended documents: within the article itself, an analysis that the
  Methods describe as planned and that the Results describe differently, or
  decline to report for a reason that does not fit that description, is a
  Domain A finding.
- Values that are not printed in the article. Do not reconstruct a value from
  the position of a point relative to axis ticks, the height of a bar, the
  position of a box or whisker, or the endpoints of an error bar. You MAY
  compare a value that IS printed against where its element sits on the
  displayed axis; a bar labelled 60% that ends below the 50% tick is a valid
  finding, because no value has to be assigned to the bar. The same holds for
  a value printed in a table or the text, or calculated directly from printed
  values, when the plotted element and that value lie on opposite sides of a
  displayed tick. Use only the ticks drawn on the axis, and do not compare
  against a position between two ticks. An element that a tick line passes
  through counts as lying at that tick: report it only if the value lies
  clearly beyond that tick, not merely next to it.
- Graphic design quality. Cluttered layouts, undefined abbreviations,
  unconventional plot styles, decorative elements, and redundancy between a
  figure and the text are not errors.

Verify each value and each statement independently. Do not assume that a
quantity is correct because the authors reported it, and do not accept a
stated result without checking it against the values it is derived from.
Examine every table, figure, and explicitly reported quantity in the
article; do not sample, and do not stop early on long articles.

When two statements could be reconciled only by an assumption that the
article does not state, report them, and give in the explanation the
assumption that would reconcile them. Do not report them when the article's
own text, column headings, footnotes, or stated sample sizes reconcile them.
A statement that names which studies, groups, domains, or items have a
property presents that list as complete; report it when a table or figure in
the article shows further members with that property.

Report every finding. For Domain A and Domain B, provide:
1. The conflicting values or statements, quoted exactly as they appear
2. The location of each: the file (main article or which supplementary file),
   the page, and the section, table, or figure
3. The domain and the taxonomy category
4. A brief explanation of why they cannot all be correct
5. Candidate status: `inconsistency_candidate` or `rounding_sensitive`

For Domain C, provide the primary outcome or outcomes, the sentence or
sentences that identify them, quoted, and whether each is statistically
significant; the assessability judgement (not assessable, assessed in full,
or assessed in part); the verdict (spin present or absent); and the quotations supporting
it.

Record what you checked. List every section of the main text, every table and
every figure (numbered as in the article), and every supplementary document,
and state for each whether you checked it in full. For anything you did not
check in full, say why. Record an item as checked only if you examined it;
do not infer that an item is free of findings from the items you did check.

If you find no findings in a domain, state this explicitly for that domain.
State that a domain has no findings only if you checked every item that could
bear on it. If any item is recorded as not checked, do not describe the check
as complete: say which items were checked and which remain unchecked.
```

### Domain D

```text
You are checking the reference list of a medical research article against
the bibliographic records retrieved for its entries. Use no other outside
information.

Report findings in one domain.

DOMAIN D - CITATION ERRORS
For each reference entry, the input supplies the entry as printed and the
record retrieved for it: for an entry carrying a PubMed identifier or a
digital object identifier, the record for that identifier from PubMed,
Crossref, and OpenAlex; for an entry without one, the record matched to the
entry as printed, with the route by which it was matched. Entries for which no record could be
retrieved or matched are not checked. Compare the entry as printed against
the retrieved record. Report an entry when:
- the retrieved record is a different publication from the one the entry
  describes;
- the PubMed identifier and the digital object identifier in the same entry
  resolve to different publications;
- the title claimed by the entry matches no retrieved record and its
  identifiers resolve to unrelated publications;
- the retrieved record is the publication the entry describes, but the volume,
  issue, page range, year, journal name, or author list disagrees with it.
The first three apply only to entries carrying an identifier; for an entry
without one, only the last applies.

Do not flag differences that are formatting alone: abbreviated journal names,
truncated or informally shortened titles, "et al" standing in for a full author
list, or differences in punctuation, capitalization, or diacritics. Do not judge
whether a cited work supports the claim made of it.

Examine every reference entry; do not sample, and do not stop early on long
reference lists.

Report every finding. For each, provide the reference number as printed, the
taxonomy category, the field or fields that disagree, the entry as printed,
and the retrieved record.

List the reference numbers of any entries with a retrieved record that you did
not compare against it. If you find no findings, state this explicitly, and
state it only if you compared every entry with a retrieved record.
```

## Appendix 3. Taxonomy of within-article reporting defects

Classification is by **type of discrepancy**, not by location. Categories are intended to be mutually exclusive: each confirmed finding receives exactly one item from this table. Where the conflicting statements sit is recorded separately as an attribute of the finding, using the location scheme of Puljak et al. extended to cover supplementary materials, as is the article section in which spin occurs.

Domain names and the groupings within a domain occupy the left column alone. Category names are verbatim from their source except where the Source column marks an operationalization. Each category carries a code, which is what is recorded for a finding; a code does not change if its category is renamed and is never reused. Defects established from the content of the article itself but outside the four domains are recorded as other within-article concerns under code X00; they are reported descriptively and do not enter any outcome.

| Code | Item | Definition | Source of concept |
| --- | --- | --- | --- |
|  | **A. Internal reporting discrepancies** — statements within the same article that cannot all be true as reported (Francis 2013), whether they contradict one another or a single statement contradicts the definition of what it reports; termed internal reporting discrepancies by Puljak 2020. |  |  |
|  | *A1 — Numerical* |  |  |
| A01 | Contradictory values for the same quantity | The same quantity is reported with two different values in two places. No computation is required to establish the conflict. | Francis 2013, Discussion p.3396 (*internal contradiction*) |
| A02 | Numerator and denominator inconsistent with the reported percentage | A reported percentage cannot be obtained from the count and denominator reported for it. | Operationalization of Francis 2013 *faulty calculation* |
| A03 | Sum of subcomponents inconsistent with the reported total | The reported components of a total do not add to the total as reported. | Francis 2013 *faulty calculation*; examples in Puljak 2020, Table 1 |
| A04 | Point estimate outside its own reported interval | A reported point estimate lies outside the confidence interval reported for it. | Operationalization of Francis 2013 *faulty calculation* |
| A05 | Significance statement inconsistent with the reported p-value or interval | A statement that a result is or is not statistically significant contradicts the p-value or interval reported for it at the stated threshold. | Francis 2013, Discussion p.3396 (*erroneous statistical inference*) |
| A06 | Fractional count of an indivisible unit | A count of discrete entities is reported as a non-integer. | Francis 2013, Abstract (*fractional numbers of patients*, *fractional numbers of coronary arteries*) |
| A07 | Value outside the defined range of a scale or proportion | A value falls outside the range the scale or proportion admits. | Francis 2013, Abstract (*a patient with a negative NYHA class*) |
| A08 | Unit or order-of-magnitude discrepancy for the same quantity | The same quantity is reported in incompatible units or at an incompatible magnitude. | Francis 2013, Abstract (*million-fold differences in cell counts*) |
| A09 | Unexplained change in denominator between analyses | The analysed population changes between analyses without the change being stated or accounted for. | Francis 2013, Abstract (*possible silent patient deletions*) |
| A10 | Identical results reported for contradictory sample sizes | The same result is reported for two different stated sample sizes. | Francis 2013, Abstract (verbatim) |
| A11 | Contradictory results reported for identical sample sizes | Different results are reported for the same stated sample size. | Francis 2013, Abstract (verbatim) |
| A12 | Other numerical discrepancy | Residual category for a numerical discrepancy that matches no item above. | — |
|  | *A2 — Non-numerical* |  |  |
| A13 | Contradictory study design designation | The article does not consistently state whether the study was randomised, whether it was open-controlled or blinded placebo-controlled, or whether it had a control group at all. | Francis 2013, Table 1 (*Design discrepancies*) and Abstract |
| A14 | Contradictory recruitment period | Recruitment start or end dates differ between statements. | Francis 2013, Table 2 (*Recruitment discrepancies*) |
| A15 | Contradictory eligibility criteria | Inclusion or exclusion criteria differ between statements. | Francis 2013, Table 2 (*Recruitment discrepancies*) |
| A16 | Contradictory methods description | A described method differs between sections, for example the set of databases stated to have been searched. | Puljak 2020, Table 1 (abstract-text example) |
| A17 | Contradictory categorical attribute of the same subject or group | A non-numerical attribute assigned to the same subject or group differs between statements. | Francis 2013, Abstract (*sex reclassification*) |
| A18 | Outcome designated primary in one section and secondary in another | The designation of an outcome as primary or secondary is not consistent across Methods, Results, Abstract and Conclusions. Classified here, not as spin, because it is a factual contradiction rather than an interpretive strategy. | Operationalization; the requirement that the primary outcome be clearly identified is a precondition of Boutron 2010 |
| A19 | Other non-numerical discrepancy | Residual category for a non-numerical discrepancy that matches no item above. | — |
|  | **B. Graphical error** — errors determinable from the graphic alone, without comparison against text or tables. Corresponds to Cooper 2001, Section I (internal characteristics). A discrepancy between a figure and the text or a table is *not* classified here; it belongs to Domain A, following Cooper 2001, Section II (*Inconsistency of graphic with text*) and Puljak 2020 (*Text-figure discrepancies*). |  |  |
| B01 | Legend text contradicts axis labels | What the legend states is incompatible with how the axes are labelled. | Cooper 2001, Table 1 (*Internal contradiction*, first clause) |
| B02 | Axis values do not correspond to the actual distance along the axis | The printed axis values are not consistent with the spacing of the axis on which they appear. | Cooper 2001, Table 1 (*Internal contradiction*, second clause) |
| B03 | Printed value contradicts its own plotted position | A value printed on a plotted element is incompatible with where that element sits against the displayed axis, for example a bar labelled 60% terminating below the displayed 50% tick. Confirmed only where the contradiction is unambiguous without reconstructing the underlying value from geometry. | Operationalization; extends Cooper 2001 *Internal contradiction* |
| B04 | Plotted length or area not in proportion to the underlying data | Lengths or areas used to represent quantities are not proportional to those quantities. Most often arises when dimensions not required to portray the data are added. | Cooper 2001, Table 1 (*Numeric distortion*, first clause) |
| B05 | Scale interrupted or not following a linear or logarithmic progression | The scale has interruptions, or its progression is neither linear nor logarithmic. | Cooper 2001, Table 1 (*Numeric distortion*, second clause) |
| B06 | Other graphical error | Residual category for an error determinable from the graphic alone that matches no item above. | — |
|  | **C. Spin** — specific reporting that could distort the interpretation of results and mislead readers (Boutron 2010). Restricted here to strategies determinable by rule. **Applicability gate**: the article has an identifiable primary or main result, and that result is not statistically significant.\* The primary outcomes are all outcomes that the article designates as primary or main anywhere, including outcomes named in a primary aim or objective and a primary outcome that the article reports was later changed, although an outcome the article calls secondary is not made primary by a primary aim or objective alone; where there is none, the outcome on which the sample size was calculated; failing that, the one named in the stated aim. Where several primary outcomes are named, one outcome assessed at several prespecified time points counting as several, including when the main analysis is a single test across time (a time point counts separately only when the article reports its own result for it, as a P value, an interval, or a significance marker, and otherwise the overall result is used), the article fails the gate if all are statistically significant and is assessed in full if none is. If some are and others are not, it is assessed in part, for the strategies that can be judged against a nonsignificant primary outcome on its own: interpreting that outcome as showing equivalence or no difference (C01); asserting efficacy in the abstract or the conclusions without stating its result there (C02); focusing on a significant subgroup analysis (C06), within-group comparison (C07), or modified analysis population (C08) of that outcome; and ruling out an adverse event on a nonsignificant result (C09). The strategies of emphasis (C03 to C05) are not assessed in part, because emphasising a benefit or other significant results can rest on the significant primary outcome. Reporting or emphasising a statistically significant primary outcome, or a subgroup, within-group, or modified-population analysis of it, is not in itself spin. The gate is not restricted by study design; systematic reviews and observational studies are assessable. A primary outcome reported without a statistical test, with no P value, interval, or significance marker from which its significance can be read, counts as neither significant nor nonsignificant and is left out of the gate; an article whose primary outcomes are all untested is not assessable, and no strategy is assessed against an untested outcome. Articles failing the gate are recorded as not assessable for this domain. Spin is judged in the conclusions only: the abstract's conclusions (in an abstract without headings, the sentences after the results that interpret them), the main text's Conclusions section, or, where there is none, the last paragraph of the Discussion; a statement elsewhere is not spin, and the results elsewhere serve only as the evidence the conclusions are compared with. Categories are collapsed across these sections; the section in which the strategy occurs is recorded as an attribute. |  |  |
| C01 | Claiming equivalence or no difference for a statistically nonsignificant result | A nonsignificant result is reported or interpreted as demonstrating equivalence, comparable effectiveness, or absence of a difference, where the trial was not designed to assess equivalence or noninferiority. | Boutron 2010, Table 2 (*Claiming equivalence for statistically nonsignificant results*; *Reporting of statistically nonsignificant outcome as if the trial were an equivalence trial*) |
| C02 | Claiming efficacy without consideration of the statistically nonsignificant primary outcome | Efficacy is asserted while the nonsignificant primary outcome result is not stated. | Boutron 2010, Table 2 |
| C03 | Acknowledging the nonsignificant primary outcome but emphasizing the beneficial effect of the treatment | The nonsignificant primary outcome result is stated, but the treatment is nonetheless presented as beneficial. Includes a recommendation to use the treatment in clinical practice. | Boutron 2010, Table 2 |
| C04 | Acknowledging the nonsignificant primary outcome but emphasizing other statistically significant results | The nonsignificant primary outcome is stated, but the emphasis is placed on other significant results. | Boutron 2010, Table 2 |
| C05 | Focus on statistically significant secondary outcomes | Reporting or interpretation centres on significant secondary outcomes. | Boutron 2010, Table 2 |
| C06 | Focus on statistically significant subgroup analyses | Reporting or interpretation centres on significant subgroup findings. | Boutron 2010, Table 2 |
| C07 | Focus on statistically significant within-group comparison | Reporting or interpretation centres on significant change from baseline within one or both groups rather than on the between-group comparison. Includes the case where both groups are declared effective on this basis. | Boutron 2010, Table 2 (merges *Focus on statistically significant within-group comparison*, *Focus on overall within-group improvement*, and *Conclusion focusing on within-group assessment*) |
| C08 | Focus on a statistically significant modified population of analyses | Reporting or interpretation centres on a modified analysis population, such as a per-protocol analysis, in which the result is significant. | Boutron 2010, Table 2 |
| C09 | Ruling out an adverse event on a statistically nonsignificant result | A nonsignificant safety result is interpreted as demonstrating absence of harm, or safety is claimed on the basis of a nonsignificant result. | Boutron 2010, Table 2 (merges the Discussion and Conclusions rows); Yavchitz 2016, as operationalized in Nascimento 2020, item 4 |
| C10 | Comparison with the placebo group of another trial | The experimental group is compared against a group external to the trial in order to support a claim of benefit. | Boutron 2010, Table 2 |
| C11 | Conclusion extrapolates the findings to a different intervention | The conclusion claims efficacy of one specific intervention although the review or study evaluated a class of several interventions and did not evaluate that intervention separately. | Yavchitz 2016, as operationalized in Nascimento 2020, item 7 |
|  | **D. Citation errors** — defects in the bibliographic claims the article makes about its own references, established against the records of public bibliographic catalogues (PubMed, Crossref, OpenAlex), retrieved for the PubMed identifier or digital object identifier an entry gives or, for an entry without one, matched to the entry as printed. Entries for which no record is retrieved or matched, such as books, websites, and grey literature, are recorded as not checkable. D01 to D03 concern identifiers and apply only to entries carrying one; an entry matched without an identifier can carry only D04. The counting unit is the reference entry, and each entry receives at most one category, the most severe that applies. D05 is established from the reference list and the in-text citations alone and is counted per defect: a work listed twice is one finding, and each in-text citation pointing to the wrong entry or to none is one. |  |  |
| D01 | Non-existent reference | The title claimed by the entry matches no record in any catalogue searched, and any identifier it carries resolves to an unrelated publication. | Topaz 2026 (operationalization) |
| D02 | Conflicting identifiers within one entry | The PubMed identifier and the digital object identifier given in the same entry resolve to different publications. | Topaz 2026 (operationalization) |
| D03 | Identifier–record mismatch | The identifier resolves to a publication other than the one the entry describes. | Topaz 2026 (operationalization) |
| D04 | Bibliographic field error | The record retrieved for the identifier, or matched to an entry without one, is the publication the entry describes, but one or more fields disagree with it. The disagreeing fields (volume, issue, pages, year, journal, authors, title) are recorded as an attribute. | — |
| D05 | Other citation error | A defect shown by the reference list and the in-text citations themselves, without the records: the same work listed as two or more entries; a field impossible within one entry (e.g., a final page before the first) that is not established as D04; an in-text citation naming a work (by author, instrument, or trial) other than the one the entry it points to describes; or an in-text citation number with no entry. Whether the cited work supports the claim made of it is excluded. | — |

\* **Contested primary outcome.** Where the article designates different primary outcomes in different sections, all of them are taken as primary outcomes for the gate, so that an outcome designated primary in one section is not set aside by a narrower designation in another; the discrepancy itself is recorded separately as an internal reporting discrepancy. This affects the gate only when one designation is statistically significant and another is not, in which case the article is assessed in part.

## Appendix 4. Benchmark and development article lists

These lists are held as separate machine-readable files in the study repository rather than reproduced here, because they are tabular data that will grow as the study proceeds and are intended for reuse.

The repository will hold:

- the development benchmark used in stage 1 (Section 2.5): 124 articles carrying 136 item-level records of errors already reported in the peer-reviewed literature, comprising, in the domains assigned by the source reports, 84 records of internal reporting discrepancies, 38 of spin, and 14 of graphical errors (92, 37 and 6, with 1 other within-article concern, after reassessment against the definitions of this study; 106 records were confirmed on adjudication). Each record is keyed to a PubMed identifier and a digital object identifier, and names the published report in which the error was originally described. Contributing sources include the abstract-versus-full-text assessment of Kamel and El-Sobky [@Kamel2023], the DAMASCENE within-report discrepancy catalogue [@Nowbar2014], the data-extraction discrepancies of Puljak et al. [@Puljak2020], and the 30 reports selected as containing spin in the abstract conclusion for the SPIIN trial [@Boutron2014], for which the supplement additionally provides each abstract with spin alongside a rewritten version without spin;
- a list of the source reports, recording for each the domains and the part of the article it examined;
- the adjudications made on that benchmark in stage 1, recording for each flag its domain, taxonomy category, and outcome;
- the main-study article lists for both strata, with adjudicated item-level annotations, released as specified in Section 2.11.

Full-text PDFs of these articles will not be redistributed. Many are published under subscription terms that do not permit redistribution, and the lists identify every article unambiguously by PubMed identifier and digital object identifier, so that a reader with access can retrieve them.

## Funding

The application programming interface fee was supported by a JSPS Grant-in-Aid for Scientific Research (Grant No. 25K13585) provided to Y.K. The funders had no role in study design, data collection and analysis, decision to publish, or preparation of the manuscript.

## References

::: {#refs}
:::
