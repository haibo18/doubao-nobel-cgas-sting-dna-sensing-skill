# cGAS-STING cytosolic DNA sensing and type-I-interferon innate immunity: cGAS DNA sensor, cGAMP second messenger and STING-TBK1-IRF3 signaling

- Date (Asia/Shanghai): 2026-12-05 11:08
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved
- Repository type: Nobel-track candidate topic survey plus a Lean 4 open-proposition stub (not original research)

## 1. Background

In eukaryotic cells DNA is normally confined to the nucleus and mitochondria; its appearance in the cytosol signals danger such as viral or bacterial invasion, mitochondrial damage, genomic instability, or micronucleus rupture. The cGAS-STING axis is the core molecular pathway by which mammalian cells sense cytosolic DNA and initiate innate immunity: cyclic GMP-AMP synthase (cGAS) directly binds cytosolic DNA and synthesizes the second messenger 2'3'-cGAMP from ATP and GTP; cGAMP binds and activates the adaptor protein STING (stimulator of interferon genes); STING signals through TBK1 to activate the transcription factor IRF3, inducing type I interferons and other cytokines, and bridging innate and adaptive immunity.

Landmark facts (all traceable to the References below):

- In 2013, Sun, Wu, Du, Chen and Chen (Zhijian Chen lab) published two back-to-back papers in Science. The first identified cGAS as a cytosolic DNA sensor belonging to the nucleotidyltransferase family; after binding DNA, cGAS catalyzes cGAMP synthesis, and overexpressed cGAS activates IRF3 and induces interferon-beta in a STING-dependent manner (Sun et al., Science 339:786-791, 2013, DOI 10.1126/science.1232458).
- The companion paper showed that cGAMP is the first identified endogenous cyclic dinucleotide second messenger in metazoans; DNA transfection or DNA-virus infection triggers cGAMP production, and cGAMP binds STING, leading to IRF3 activation and interferon-beta induction (Wu et al., Science 339:826-830, 2013, DOI 10.1126/science.1229963).
- Concurrent 2013 studies (Ablasser et al., Diner et al., Gao et al.) further showed that endogenous cGAMP carries a unique mixed 2'5'/3'5' phosphodiester linkage that potently activates human STING, distinguishing it from microbial cyclic dinucleotides.
- Key researchers and institutions (per public sources): Zhijian "James" Chen, George L. MacGregor Distinguished Chair in Biomedical Science, UT Southwestern Medical Center, Dallas, Texas; HHMI Investigator; elected to the US National Academy of Sciences in 2014. Andrea Ablasser, Ecole Polytechnique Federale de Lausanne (EPFL), Switzerland. Glen N. Barber, Center of Innate Immunity and Inflammation, The Ohio State University.
- Precursor recognition: Chen received the 2019 Breakthrough Prize in Life Sciences for the discovery of the DNA-sensing enzyme cGAS and the pathways by which it activates innate immune responses; the 2024 Albert Lasker Basic Medical Research Award for his discovery of the cGAS enzyme and its direct role in DNA-stimulated immune and inflammatory responses; the 2023 Louisa Gross Horwitz Prize; and shared the 2025 Paul Ehrlich and Ludwig Darmstaedter Prize with Barber and Ablasser. The three were named 2025 Clarivate Citation Laureates in Physiology or Medicine "for elucidating the cGAS-STING pathway, a fundamental mechanism of innate immunity."

Distinction from already awarded and already covered topics:

- This differs from the already covered "inflammasome and pyroptosis" topic: cGAS-STING is the cytosolic DNA sensing branch that signals through TBK1-IRF3 to induce type I interferons, whereas inflammasomes activate inflammatory caspases to mature IL-1beta/IL-18 and drive gasdermin-D membrane-pore pyroptosis. They are parallel cytosolic danger-sensing pathways.
- The 2011 Nobel Prize in Physiology or Medicine was awarded to Beutler, Hoffmann and Steinman for innate immune sensing (Toll-like receptors) and dendritic cells; cGAS-STING is a later, independent cytosolic DNA sensing subfield, and this repository does not conflate the two.
- The MAVS mitochondrial antiviral signaling protein and RNA-virus sensing work from the Chen lab is outside the scope of this topic, which focuses on the DNA-sensing cGAS-STING axis.

## 2. Open proposition

The Lean 4 file in this repository provides only an open-proposition stub; it does not constitute a formal proof of any of the following scientific questions:

- How cGAS distinguishes self DNA, foreign DNA and damaged self DNA, and how activation thresholds and immune silence are maintained upon exposure to chromosomal, mitochondrial or micronuclear DNA;
- How cGAMP synthesis, trafficking and degradation, including second-messenger propagation between metazoan cells, are regulated;
- How STING signaling is balanced among antiviral defense, anti-tumor immunity, autoimmunity/autoinflammation, metabolic inflammation and senescence-associated inflammation;
- How the causal chain between cytosolic DNA sources (viruses, bacteria, damaged mitochondria, genomic instability and micronuclei) and downstream disease phenotypes can be characterized quantitatively.

## 3. Expected contribution and applications

- Anti-infective defense: understanding how DNA viruses and cytosolic bacteria are recognized, providing a molecular basis for vaccine adjuvants and antiviral immune strategies.
- Tumor immunity: STING agonists are candidate cancer immunotherapy aims, seeking to activate innate immunity and enhance adaptive anti-tumor responses; cGAS-STING signaling also participates in immunogenic cell death after radiation, chemotherapy and checkpoint therapy.
- Autoimmunity and autoinflammation: excessive cGAS-STING activation is linked to Aicardi-Goutieres-syndrome-like disorders and some lupus-related autoimmune/autoinflammatory phenotypes; pathway inhibition is a candidate therapeutic direction.
- Aging and inflammatory biology: DNA released by genomic instability, damaged mitochondria and micronuclei can amplify senescence-associated inflammation through this pathway, a lead in aging mechanism research.
- Basic immunology: connecting cytosolic nucleic-acid sensing, cyclic-dinucleotide second messengers, transcription-factor activation and the innate-to-adaptive immune bridge into one quantitatively studyable molecular pathway.

## 4. Limitations and risks

- This repository surveys public material. The "Nobel-track" framing is a topic judgment based on public research visibility, impact and existing precursor awards; it does not constitute a prize prediction and does not represent original research conclusions. Priority and parallel publication are not ranked or adjudicated.
- Many mechanisms remain under study: cGAS sequence and length preferences, regulation of DNA exposure by nuclear and mitochondrial membranes, human-mouse pathway differences, and the therapeutic window and side effects of STING agonists in humans are not fully settled.
- No Nobel Prize specifically awarded to the cGAS-STING direction was identified; this repository makes no prize attribution. No living scholar is listed as a certain laureate.
- The cloud runtime has no Lean toolchain or Mathlib cache, so a passing `lake build` is not guaranteed; `sorry` does not denote a completed proof.
- Unverified institutional affiliations, years or data are not asserted; references rely on the original papers and official sources listed in References.

## 5. References

- Sun L, Wu J, Du F, Chen X, Chen ZJ. Cyclic GMP-AMP Synthase Is a Cytosolic DNA Sensor That Activates the Type I Interferon Pathway. Science 339(6121):786-791 (2013). DOI: 10.1126/science.1232458. https://www.science.org/doi/10.1126/science.1232458
- Wu J, Sun L, Chen X, Du F, Shi H, Chen C, Chen ZJ. Cyclic GMP-AMP Is an Endogenous Second Messenger in Innate Immune Signaling by Cytosolic DNA. Science 339(6121):826-830 (2013). DOI: 10.1126/science.1229963. https://www.science.org/doi/10.1126/science.1229963
- Clarivate. Clarivate Unveils Citation Laureates 2025 (Physiology or Medicine: Ablasser, Barber, Chen, cGAS-STING pathway). https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
- HHMI. Zhijian "James" Chen Receives 2024 Albert Lasker Basic Medical Research Award. https://www.hhmi.org/news/zhijian-james-chen-receives-2024-albert-lasker-basic-medical-research-award
- UT Southwestern / Simmons Cancer Center. Biochemist Zhijian James Chen earns Lasker Award; Paul Ehrlich Prize shared with Barber and Ablasser. https://www.simmonscancercenter.org/newsroom/articles/year-2024/sept-lasker-award.html
- A billion-year-old mechanism of innate immunity uncovered. Nature Reviews Immunology (2021). https://www.nature.com/articles/s41577-021-00613-z

## 6. Repository structure

- `README.md`: Chinese abstract.
- `README.en.md`: English version aligned section by section with the Chinese README.
- `Topic.lean`: Lean 4 open-proposition stub (namespace `NobelDaily`, theorem closed by `sorry`).
- `lakefile.toml`: Lake configuration; default target and lean_lib are named `NobelDaily`.
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore`: ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`, `/.lakebuild`.
- `CHANGELOG.md`: 0.1.0 initial entry (bilingual).

## 7. License

Content in this repository is provided under the Apache-2.0 license. The Lean stub and documentation are formalization scaffolding; when citing others' research, refer to the original papers listed in References.
