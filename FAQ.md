# How to read these projects

The questions below come from the discussions under the X posts logged on this map (92 threads, about 1,300 posts, read on 12 December 2026). They are the ones asked most often, together with the most frequent objections and misreadings, answered for lawyers.

## What Lean checks

### 1. What does it mean that a law was "formalised in Lean"?

Usually less than the headline suggests. In most projects on this map (route A, more than half of them) a script turns the official text into data (acts, articles, cross-references, dates of entry into force), and Lean proves facts about that data, for instance that every cross-reference points to a provision which exists and is in force. The words of the provisions are stored as text, which Lean does not read. Fewer projects write legal rules as programs (route B, e.g., tax or benefit calculations) or model legal reasoning (route C, e.g., obligations, exceptions and several readings of one provision). The route of each project is shown in its card.

### 2. If a fault is "proved in Lean", is the law wrong?

Not necessarily. A proof shows that a claim follows from the model of the law, in the same way as the conclusion of a syllogism depends on its premises. If a script misread the text (e.g., a footnote taken for an article, a range of articles split wrongly), Lean proves a fault that exists only in the model, and several projects say that most of their proved faults are such artefacts. Moreover, a reference to a repealed act is not always an error, as transitional provisions, static references and clauses that redirect references to a successor act are common. A flag is, therefore, a reason to read the provision again.

### 3. Who found the faults: Lean, a script or a language model?

In most projects, a script or a language model finds candidate faults, and Lean then checks those that can be stated as a claim about the model (e.g., "article 12 cites article 40a, which does not exist"). Faults that depend on the meaning of words (e.g., two provisions that seem to contradict each other) are usually found by a language model reading the text, and Lean cannot confirm them. For this reason, the Faults tab keeps three figures apart: faults the project says Lean proves, faults it confirmed after a check, and faults found by reading only.

### 4. Why Lean, and not an ordinary script, Catala or another tool?

For checking cross-references, an ordinary script finds the same broken links, and some authors say so openly. What Lean adds is a record of the check which anyone can verify again on their own computer, and a way to state more demanding claims later in the same system. For calculations prescribed by law (taxes, benefits), languages designed for legislation, such as Catala, are more mature, and the map keeps a few of them as reference points (route E). Nevertheless, whether Lean suits law better than these tools is still an open question.

## Law is not mathematics

### 5. Can vague legal terms be formalised at all?

Only partly, and the better projects say so. Terms such as "reasonable", "public order" or "necessary in a democratic society" are applied by courts to the facts of a case, and no proof assistant decides how. A formal model can, however, make the choice visible: it may keep a disputed term as an open parameter, compute the outcome under each reading, or return "unknown" where the text gives no answer. For instance, one project on India's 2026 delimitation laws computes every rounding rule side by side, because the Acts do not state one.

### 6. What about case law and interpretation?

Most projects cover legislation only. A provision may stay in the text but lose its force through a judgment (e.g., a declaration of unconstitutionality not yet reflected in the consolidated text), and a structural check will not see it. A few projects model court decisions (e.g., the interpretations of Taiwan's Grand Justices, Austrian supreme-court case law per rule) or citations between judgments, but none captures how courts read a provision. A model of the statute book, therefore, shows the text as published, and the way courts apply it has to be checked separately.

### 7. Can Lean tell whether a law is constitutional, or who is right in a dispute?

No. Constitutional review, the qualification of facts and the weighing of arguments belong to the highest level of the ladder used on this map (L4: facts, judgment and legal weight), which no project claims to check. A project may prove, for instance, that an amendment procedure was followed in the text as modelled, or that a tax formula gives the same result for all incomes in a bracket. However, it does not decide how a court will rule.

## Reading the results

### 8. How should I read the large numbers on this map?

With care, as these are figures reported by the projects themselves. Units differ (acts, articles, provisions, amendments), several projects cover the same law with different parsers, and a high rate of faults per 1,000 references mostly shows how a given parser counts. The map copies the figures from each README without re-running them. When comparing countries, it gives ranges and never a total, as adding up the results of different projects counts the same law twice.

### 9. Has a lawyer checked these results?

Rarely. Many projects state that no lawyer reviewed their findings. Moreover, the "second reading" that some of them report is often done by another language model. The Faults tab shows where a project re-read a sample of its own findings and by whom (by hand or by AI). The quality bar on the map says only that the code builds and may be reused, and leaves open whether the model reads the law correctly.

### 10. What can a lawyer use this for?

At the moment, mainly for checking texts rather than for deciding cases. Structural checks may help legislative drafters to find broken references and numbering errors in a bill before it is adopted, those who prepare consolidated texts, and those who work with several language versions of one act (e.g., EU law or treaties with several authentic texts). Some projects also offer a searchable statute book with its amendment history. Nevertheless, whether a model reads a provision correctly is still for a lawyer to decide, and this is where lawyers may contribute most.
