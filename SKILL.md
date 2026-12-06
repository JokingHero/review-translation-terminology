---
name: translation-terminology
description: Apply biological translation terminology when defining terms, interpreting evidence, writing scientific prose, reviewing manuscripts, or drafting rebuttals about ORFs, translons, translation products, and decoding.
---

# Translation terminology

Use this terminology for definitions and new prose. Preserve quotations and named catalog conventions.

## Writing style

Avoid em dashes entirely. Use periods or commas only (no parentheses, no en dashes, no hyphen-as-dash substitutes). If a thought needs separation, end the sentence or use a comma.
Avoid Superficial -ing phrases. "highlighting...", "ensuring...", "reflecting...", "showcasing...", "fostering...". Delete or expand with real sources.
Avoid Vague attributions. "Experts believe", "Industry reports suggest", "Some critics argue". Name the source or delete.
Avoid "Not just X, but Y." State the point directly instead.

## Choosing a term

When defining a term, name the entity and the criterion that distinguishes it. An ORF can be identified in sequence alone. A translon is defined by a translation event. A polypeptide is a molecule. A CDS annotation records a claim about a translated region and its product. A term can have more than one use, as with *protein*. For a retired term, give the proposed replacement for the author's intended meaning.

When drafting or revising prose, preserve what the evidence establishes. Name the reference translon, molecule, genetic code or catalog when the distinction depends on it. Replace *non-canonical* with the particular property at issue, such as a non-AUG start or absence from a named catalog. Keep a catalog's own label when describing its entries. A new database release can change annotation status without changing the molecule. An RNA labeled non-coding can share features with mRNAs and undergo translation.

When interpreting evidence, ask which observation supports each claim. Junction reads can support a transcript structure. Ribosome profiling can support translation of a region. A confidently assigned peptide can support a product's existence, though a peptide shared by isoforms cannot identify its source uniquely. Translating a region can affect RNA stability or regulate another translon. Conservation can reflect selection on those effects. A biochemical activity and an effect on organismal fitness each require their own evidence.

Check how the annotation represents the event before inferring a mechanism. An annotation can use a two-nucleotide pseudo-intron to represent frameshifting, as in human PEG10, or omit a base from a predicted transcript, as in macaque OAZ1. Neither representation establishes that cells splice or edit the corresponding RNA. A format allowing one CDS per transcript can represent different products of one RNA as separate transcript models.

## Reviewing a manuscript

Start with the claim in its paragraph. Identify the authors' convention, including any definition they adopt from a catalog or cited paper. Trace the term into the results, figures, and conclusions. Check which entity each verb acts on, what the units measure, and what the authors count. For example, two initiation sites can support two translation paths. To conclude that the RNA is polycistronic, the authors also need grounds for counting two distinct proteins.

Check whether a term changes meaning across passages. In particular, non-canonical does not mean noncoding, a translated region is not its molecular product, and an annotation change does not change the molecule.

Check what each verb and measurement describes. A gene can encode a 19-residue polypeptide. A translon can specify an 84-residue product. Neither the gene nor the translon is an amino acid molecule. Expressing an ORF's length in amino acid equivalents is acceptable shorthand when the referent is clear.

Before flagging shorthand, expand the intended entity and action. For example, a genomic ORF being transcribed can mean that the DNA region containing it is copied into RNA. If the context makes that meaning clear and correct, treat expansion as optional clarification.

Uncharacterized describes missing knowledge, not absence of function. Pseudogenic origin or an lncRNA annotation does not by itself exclude translation or a peptidein product. Specify whether function refers to initiation, the act of translation, or the molecular product. A definition that makes no claim about function does not imply absence of function. A start codon can have an initiation function even when the resulting product has no known function.

For each consequential issue, give a location the reader can find and quote the shortest passage that preserves the claim. Explain which distinction matters and offer the smallest correction the evidence supports. Check whether evidence elsewhere in the paper resolves the ambiguity. Group repeated uses under one finding and list their locations. Discuss a later use separately if it changes a different conclusion.

Lead with wording that changes or obscures a scientific claim. Distinguish errors in entity or meaning from optional naming preferences. An ORF described as encoding a translon confuses a region with its product and requires correction. Replacing UTR with leader or trailer is a convention choice when the reference is clear. Recommend newer terminology when it resolves a specific ambiguity. Preserve established terminology that the authors use consistently and correctly.

In a rebuttal, show how the correction affects the specific inference. Distinguish evidence that an RNA region undergoes translation, evidence for a particular molecular product, and evidence for that product's function. A wording correction can leave competing biological explanations open. State which conclusions the evidence still permits and follow the requested rebuttal format.

When comparing biological explanations, identify the evidence shared by the models and the evidence that distinguishes them. Compatibility with shared evidence does not establish equal support. Check whether the original study already considered or adopted the proposed alternative.

Before finalizing, check your proposed corrections and conclusions against the same distinctions. Verify that each grouped correction applies to every listed example. Do not turn a preferred naming convention into a factual objection.

## Translation units and counting rules

**Co-translon**. A translon on the same RNA molecule as another translon. The translons may overlap or lie apart.

**Co-encoded polypeptides**. Polypeptides produced from the same RNA. One translon can yield both chains through StopGo, or different translons can yield them. The products may share sequence or have entirely different sequences.

**Translon isoforms**. Translons on the same RNA that share codon sequence. Alternative initiation, readthrough, and frameshifting can generate these partially shared translation paths.

*Example.* Two paths that share codon sequence on one RNA qualify as translon isoforms. If the paths belong to different transcripts of the same gene, they fail the shared-RNA criterion.

**Translome**. The set of translons in a specified biological system. An RNA with three distinct translons contributes three members to the set.

**Translatome**. In broad usage, the term covers translation across a biological system, including ribosome pauses and translation parameters. A narrower usage counts translated regions. *Translome* has also been used to count translated genes. Specify what each count measures before comparing it with a count of translons.

**Translon**. The region a ribosome decodes from initiation to termination. It can start at a non-AUG, end without a stop codon, change frame, include two decoded segments separated by a bypassed gap, or span RNA molecules. It can exist without an elongated polypeptide or a known function. A start immediately followed by a stop permits initiation and termination without elongation.

**Open reading frame (ORF)**. An ORF is a sequence feature defined under a specified genetic code. A *stop-stop ORF* is an in-frame stretch of sense codons between stop codons. A *start-stop ORF* runs from an allowed start codon to the next in-frame stop. Specify the start convention for the latter. An ORF can occur in untranscribed or untranslated sequence. Use *translon* for the region decoded by ribosomes.

**Coding sequence (CDS)**. A CDS annotation asserts that a translon encodes a protein. Criteria can vary by resource. A CDS can span multiple ORFs, and protein-coding role is also a possible use of the term outside annotation.

**Cistron**. In new prose, use *translon* for a translated region or *CDS* for an annotated protein-coding region. Retain the established transcript descriptors *monocistronic* and *polycistronic*.

**Monocistronic**. An RNA that encodes one distinct protein. Isoforms of that protein count together.

**Polycistronic**. An RNA that encodes more than one distinct protein. Count isoforms of the same protein together. Finding another translon alone does not establish that the RNA is polycistronic.

*Example.* An RNA encoding only two isoforms of one protein is monocistronic. If it also encodes a second distinct protein, it is polycistronic.

**Operon**. Adjacent genes on the same strand co-transcribed into one RNA. The genes can encode functional RNAs, including rRNAs.

**Transcription unit**. The DNA segment transcribed from initiation through termination. Some conventions also include the promoter and the full terminator.

**Locus**. Genomic coordinates at any resolution, from a single nucleotide to a chromosome.

## Position on a transcript

Use the ORF forms for sequence features, which may be untranslated. Use the translon forms for decoded regions and compare their actual endpoints. For upstream overlapping, internal and downstream overlapping translons, specify the different frame relative to the reference. A shared stop and an alternative in-frame start can instead produce an N-terminal isoform.

**5′ untranslated region (5′ UTR) → 5′ leader / 5′ flanker**. Use *5′ leader* or *5′ flanker* for the entire transcript region 5′ of a reference translon, regardless of translation within it. Use the CDS as the reference when the transcript has one CDS. Specify the reference translon when several are possible. Name the established term when introducing its replacement, as in "5′ leader (previously known as 5′ UTR)."

**3′ untranslated region (3′ UTR) → 3′ trailer / 3′ flanker**. Use *3′ trailer* or *3′ flanker* for the entire transcript region 3′ of a reference translon. It can contain translation. On first use, introduce “3′ trailer (previously known as 3′ UTR).” Use the CDS as the reference when the transcript has one CDS. Specify the reference translon when several are possible.

**Upstream ORF (uORF) → upstream translon (uTranslon)**. In strict positional usage, a translon that starts and ends 5′ of the reference translon's start. Broader usage includes upstream overlapping translons in a different frame. A same-frame upstream start with a shared stop yields an N-terminal extension relative to the reference CDS product.

**Upstream overlapping ORF (uoORF) → upstream overlapping translon (uoTranslon)**. A uoORF is a stretch of codons with a potential start upstream of the reference and an overlap in a different frame. A uoTranslon is the region actually decoded from an upstream start into the reference translon in a different frame. Neither definition requires the region to end inside the reference.

**Internal ORF (iORF, intORF, nested ORF, nORF) → internal translon (intTranslon, iTranslon, nTranslon)**. A translon wholly within the reference translon in a different reading frame. A same-frame internal start with a shared stop yields an N-terminal truncation relative to the reference CDS product.

**Downstream overlapping ORF (doORF) → downstream overlapping translon (doTranslon)**. A translon that starts within the reference translon in a different reading frame and extends beyond its end.

**Downstream ORF (dORF) → downstream translon (dTranslon)**. A translated region lying entirely 3′ of the reference translon.

**lncRNA-ORF → translon on an annotated lncRNA**. A region that ribosomes translate on a transcript annotated as an lncRNA.

**Intergenic ORF → translon at an intergenic locus**. A translated region outside the loci covered by the specified gene annotation, including sequence beyond the outermost annotated genes.

## Names for translated regions and their evidence

**Non-canonical ORF (ncORF)**. In new prose, replace this umbrella term with a description of the intended property, mechanism, evidence or annotation status. There is no single biological class for all translons outside CDS annotation.

**Novel translon**. A newly identified translated region. *Novel* describes discovery status at the time of the report.

**Unannotated translon**. A translated region absent from the specified reference annotation. A previously reported translon can still be unannotated.

*Example.* A translated region reported years ago is missing from the current annotation. It is unannotated. Calling it novel would require a discovery claim.

**Non-AUG-initiated translon**. A translon whose initiation codon is other than AUG.

**Trans-frame translon**. A translon that spans reading frames relative to a stated reference. In ribosomal frameshifting, the ribosome changes frame on the RNA it translates. After transcriptional slippage, the ribosome can stay in one frame on the altered RNA while the translon spans two frames relative to genomic DNA.

**Immunopeptide-encoding translon**. A translon whose product yields a peptide presented by MHC. The presented peptide may be a fragment of the translation product.

**Small ORF (smORF) / short ORF (sORF)**. Use *short ORF* for a sequence feature or *short translon* for a short region that ribosomes translate.

**Translated ORF (tORF)**. Use *translon* for the region that ribosomes decode.

**Ribo-seq ORF → Ribo-seq-supported translon (evidence qualifier)**. Use *Ribo-seq-supported translon* when the ribosome profiling data support translation of the region. Identify what feature of the profiling data supports the translation claim. State annotation status separately when relevant.

**Putative ORF (pORF)**. Specify what is uncertain. A *putative translon* is a region suspected of undergoing translation. Expanding pORF as *putative ORF* distinguishes this use from *primary ORF*.

**Primary ORF (pORF) / main or major ORF (mORF)**. The primary ORF is the ORF treated as the main coding region. Identify the reference CDS when describing another region relative to it.

**Alternative ORF (AltORF)**. Give the resource's definition when reporting an AltORF. For a translated region, use *translon* and identify the reference.

**Unclassified / uncategorized translon**. Use either qualifier when translation is known and the region has yet to be assigned to a more specific class.

**Uncharacterized translon**. A region known to be translated whose properties or biological role remain to be characterized.

**Hypothetical / putative translon or product**. Qualify the entity for which evidence is incomplete. For example, *hypothetical microprotein* describes an inferred product even when translation of its region has support.

**Phylogenetically supported translon**. A translon for which comparisons across evolutionary lineages support translation. Specify what the comparative evidence supports. State the threshold if the analysis uses one. Support for translation alone does not establish selection on the product.

## Translation paths and regulatory roles

**Ribosome decision graph (RDG)**. A graph of alternative ribosome paths along an RNA. Branch points represent events where ribosomes take different paths. A translon can span several edges. The graph can relate translons without selecting one CDS as the reference.

**Inhibitory translon**. An emerging term for a translon whose translation reduces translation of a specified target translon in a given context.

**Activating translon**. An emerging term for a translon whose translation increases translation of a specified target translon in a given context.

**Sensory translon**. Emerging label. Specify its intended meaning when using it.

**Sink translon**. Emerging label. Specify its intended meaning when using it.

**Isoform-switcher translon**. Emerging label. Specify its intended meaning when using it.

## Products and annotation

**Polypeptide**. A polymer of amino acids linked by peptide bonds. The term alone makes no claim about origin, detection, function or annotation.

**Protein splicing**. An intein excises itself from a precursor and the flanking segments, called exteins, join by a peptide bond. Split inteins can join exteins from separately translated precursors.

**NRP**. A non-ribosomal peptide assembled without ribosomes or an mRNA template.

**RiPP**. A ribosomally synthesized and post-translationally modified peptide. Classify by biosynthetic history. Identification of translated precursors established that thiopeptides previously considered NRPs are RiPPs.

**CAT tail**. An untemplated carboxy-terminal alanine and threonine extension that ribosome-associated quality control adds to a stalled nascent chain on the large subunit after mRNA dissociation.

**Protein (broad usage)**. Any molecule composed of amino acids. *Protein* can also refer collectively to a bulk mixture of such molecules.

**Protein (annotation category)**. A polypeptide that meets the resource's criteria for protein annotation, such as evidence of evolutionary selection or experimental evidence of function. A product confidently detected by proteomics with insufficient evidence of function can be annotated as a *peptidein*.

**Peptidein**. A translated product confidently detected by proteomics with insufficient evidence of a specific cellular function for protein annotation. Further evidence can qualify it for protein annotation. The two labels are mutually exclusive in this annotation scheme.

**Micropeptide**. A polypeptide below a chosen length threshold, typically 100 amino acids. The term describes size.

**Microprotein**. A small protein, typically under 100 amino acids, with no universal cutoff. In reference annotation, it must also meet the resource's criteria for a protein.

**SEP / sPEP**. The immediate polypeptide product of a short translon, regardless of established function. A product meeting the relevant protein criteria may be described as a microprotein.

**Alternative protein (AltProt)**. Any one of two or more proteins from the same gene locus. This includes reference products and protein isoforms. A narrower catalog convention excludes reference proteins and their sequence-related isoforms.

**Cryptic peptide**. A polypeptide from a region presumed to be non-coding. The term applies regardless of MHC presentation.

**Immunopeptide**. A peptide presented by an MHC molecule. The category can apply to a processed fragment and says nothing on its own about the source region's annotation.

**Neoantigen**. A tumour-specific antigen, often arising from a somatic genetic alteration.

**Signal peptide**. A peptide sequence that directs a nascent protein to a cellular destination.

**Secretory peptide**. A peptide released through secretion. Specify any narrower criteria used in the analysis.

**Ribosome-stalling peptide**. A peptide whose synthesis causes the translating ribosome to stall. Specify how stalling was assessed when applying the label.

**Effectively neutral peptide**. Suggested label for a peptide whose effects are effectively neutral in the relevant context. State the evidence for neutrality and any fitness threshold used. An undetected effect alone does not establish neutrality.

**Rapidly degraded polypeptide (RDP) / rapidly degraded peptides**. A short-lived polypeptide. These products can place a load on degradation machinery. Rapid turnover alone establishes lifetime. Some degradation products contribute to antigen presentation.

**Defective ribosomal product (DRiP)**. A rapidly degraded polypeptide that can arise through premature termination, translation of a retained intron, or protein misfolding. Its degradation can supply peptides for MHC-I presentation.

## Isoforms, terminal differences and proteoforms

**Protein isoform**. One of two or more proteins from the same locus with distinct sequences that share some amino acid sequence. This criterion sets no minimum length or percentage of shared sequence.

**N-terminal isoform (Nt-isoform)**. A protein isoform whose amino acid sequence differs specifically at the N terminus relative to the reference protein.

**C-terminal isoform (Ct-isoform)**. A protein isoform whose amino acid sequence differs specifically at the C terminus relative to the reference protein.

**N-terminal proteoform (Nt-proteoform)**. A proteoform whose sequence or post-translational modifications differ specifically at the N terminus.

**C-terminal proteoform (Ct-proteoform)**. A proteoform whose sequence or post-translational modifications differ specifically at the C terminus.

**N-terminal extension (NTE)**. Additional N-terminal sequence relative to the product of a specified CDS.

**N-terminal truncation (NTT)**. Loss of N-terminal sequence relative to the product of a specified CDS.

**C-terminal extension (CTE)**. Additional C-terminal sequence relative to the product of a specified CDS.

**C-terminal truncation**. Loss of C-terminal sequence relative to the product of a specified CDS.

**Protein species**. A chemically distinct product of translation and post-translational processes. Calling it a protein species makes no claim about a shared gene of origin.

**Proteoform**. A particular molecular form of a protein from a single gene. Differences in composition distinguish proteoforms. A change in conformation alone does not.

**Proteoform family**. The proteoforms assigned to one gene. Products with unrelated sequences may share a family if assigned to the same gene. Use *protein isoform* when shared sequence matters. For example, assigning the MIEF1 upstream product to MIEF1 or to a separate nested gene changes which proteoform family contains it.

## Decoding and codon assignments

Describe four properties separately. How widely does the outcome occur across RNAs? Does it change the decoded path or only its product? Does the assignment differ from the reference code? To what extent do outcomes compete at the same site under the same conditions? A variant assignment can also have competing outcomes.

**Decoding**. Interpretation of a nucleic acid sequence as a protein sequence.

**Reading frame**. One of three ways to group a nucleotide sequence into consecutive triplet codons.

**Alternative decoding**. Interpretation of the same nucleic acid sequence so that it yields more than one distinct polypeptide sequence.

**Competing decoding**. Two or more outcomes compete at the same mRNA site across rounds of translation in a specified biological context. State the cutoff used to distinguish competing outcomes from background error.

**Codon assignment**. The default interpretation of a codon in a cell or compartment can include a signal for frameshifting as well as an amino acid or termination.

**Variant codon assignment / variant assignment**. An assignment that differs from a stated reference, usually the standard code. It can also be competitively decoded within a system.

**Codon reassignment**. Reassignment is the change that gives rise to a variant code. A variant assignment describes the resulting difference from a reference code. Reassignment can be conditional, and outcomes can compete during a transition.

**Codon redefinition**. A local change in codon meaning in one or a few mRNAs. One form changes which amino acid the ribosome incorporates. Reassignment changes the genetic code of the translation system.

**Genetic code**. The rules specifying default codon meanings in a translation system. A default assignment can specify an amino acid, termination, or a frameshift. Individual decoding outcomes can depend on context or compete with one another.

**Polysemy**. More than one meaning across a translation system, largely independent of local RNA context and above ordinary error background.

**Homonymy**. Genome-wide or system-wide differences in interpretation based on context or position. Initiation-specific interpretation can qualify. Homonymy can overlap with polysemy or recoding.

**Recoding**. Alternative decoding limited to particular sites in one or a small subset of mRNAs. Recoding is usually adaptive.

**Mistranslation**. RNA decoding that departs from the relevant code and has no known evolutionary selection to produce the product. A measured benefit alone does not demonstrate selection.

**Substitutant**. Any instance of incorporation of an amino acid different from the one assigned to its codon by the relevant genetic code. A change in RNA sequence can produce an apparent substitution relative to the DNA prediction even when the ribosome decodes the RNA as assigned.

## Translation events and changes to RNA

**Byp**. The untranslated RNA interval a ribosome skips during translational bypassing.

**Translational bypassing**. A ribosome skips at least three nucleotides without decoding them as amino acids. One translon comprises the two decoded RNA segments, which may fall inside or across sequence-defined ORFs.

**Ribosomal frameshifting**. A ribosomal shift that leaves a one- or two-nucleotide overlap or gap between successive codons in the same translon. A productive shift contributes to protein expression. An abortive shift yields a truncated product. A skip of at least three nucleotides is bypassing.

**Abortive translation**. Translation ends before the ribosome reaches a stop codon. The translon ends at the point where elongation ceases.

*Example.* Loss of the elongating complex before a stop codon qualifies as abortive translation. Termination at an unexpectedly early stop codon still counts as reaching a stop.

**Ribosome drop-off**. Dissociation of the elongating complex before it reaches a stop codon. The translon ends at dissociation.

**Stop codon readthrough**. An amino acid is incorporated at a codon normally assigned to termination in that code, and translation continues in the same frame. The resulting translon extends into the next in-frame ORF.

**Selenocysteine insertion**. Incorporation of selenocysteine in specific mRNAs, usually at UGA. At a stop, it can extend the translon. At a codon with a sense assignment it can change the product while leaving the translon unchanged.

**StopGo**. A ribosome fails to form a peptide bond and continues elongation. This produces two separate polypeptides from one translon. In other rounds the bond can form, yielding a full-length chain.

**Polyprotein**. Several protein components encoded in one translon. Proteolysis can release components from a continuous precursor. At a StopGo junction, the ribosome continues translation and produces separate chains because the joining peptide bond never forms.

**IRES**. An internal ribosome entry site is an RNA element that recruits ribosomes independently of the 5′ cap and permits initiation within the RNA.

**Leaky scanning**. A scanning ribosome passes a potential start codon and continues scanning downstream.

**Translation reinitiation**. A small ribosomal subunit retained on the same mRNA initiates at another start after translation of the upstream translon. The definition does not require intervening scanning.

**trans-Translation**. A template switch during elongation produces one translon distributed over two RNA molecules, or theoretically more. The established example uses tmRNA.

**Transcriptional realignment / transcriptional slippage**. During transcription the nascent RNA shifts relative to its DNA template, adding or omitting nucleotides in the transcript. A ribosome can stay in frame on that RNA while its path appears to change frame relative to the DNA.

**RNA editing**. Nucleotide modification, insertion or deletion during or after transcription that changes the RNA sequence relative to its DNA template. The ribosome may decode the edited RNA normally even when the product differs from the DNA-based prediction.

**RNA modification**. Modification of an RNA nucleotide during or after transcription. The general term does not require the resulting RNA sequence to differ from the DNA-based prediction.
