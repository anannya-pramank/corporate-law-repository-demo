# Methodology

How the Corporate Law Repository is built: from official PDFs and written opinions to a site where every provision can be read, linked, searched and asked about.

The guiding rule is **deterministic first**. Collecting, sectioning, linking and checking are done by written rules that give the same result every time and can be traced to a source. AI models are used in a few narrow places, listed in section 8.

## 1. Sources

- **Law** (Acts, rules, regulations, circulars, directions, guidance) is taken from official government and regulator publications. The original PDF is kept beside the extracted text.
- **Repealed laws are kept** next to the laws that replaced them, and marked as repealed, because older opinions cite the old section numbers.
- **Opinions** are selected by rules that look at the kind of document, its structure and who wrote it. Drafts and versions of the same opinion are grouped, and one is treated as current.

## 2. Text extraction

1. Text is read from the PDF's own text layer. Scanned pages go through optical character recognition (OCR).
2. Extracted text can be compared, page by page, with the words in the PDF's text layer. A page that lost words, usually because a table was skipped, is read again with a different method.
3. Headings printed in the page margin, as in Gazette prints, are matched to the section they belong to.
4. Running headers, page numbers and other print furniture are removed.

## 3. Structure

Each document is split along **its own divisions**: chapters, sections, sub-sections, clauses, provisos, schedules.

- A number at the start of a line is accepted as a section only if it fits the sequence and the document's layout. This keeps out list items, footnotes and quoted text.
- Where a law has an arrangement of sections (a table of contents), it is used to confirm the headings in the body.
- Every provision gets a stable identifier and a citation label, such as `s. 186(2)(b)`, so it can be linked to directly.

## 4. Links between documents

For each reference in an opinion or a law, such as "section 185 of the Companies Act, 2013":

1. The provision number and any range or list ("sections 230 to 232") are read out.
2. The law is identified, in this order: the law named beside the number; a short form the document defines for itself ("the Act"); the law the document is mainly about.
3. If the words name a law that is not in the repository, **no link is made**. A missing link is better than a wrong one.
4. A link is created only if that provision exists in the text held.

These links run both ways: an opinion shows the provisions it discusses, and a provision shows the opinions that discuss it.

## 5. Storage

Each document is stored in three forms:

| Form | What it is for | AI model needed? |
|---|---|---|
| Structured text with its provisions, plus the original PDF | Reading, linking, citing | No, except OCR for scans |
| Keyword index (full-text search with BM25 ranking) | Exact terms and section numbers | No |
| Embeddings (each passage as a list of numbers that captures its meaning) | Finding a provision when the wording differs | A small embedding model |

Passages follow the divisions of the document rather than a fixed length, so a result can point to a provision and a page. Each whole section also has its own embedding.

## 6. Search

1. The query runs against the keyword index and the embeddings together.
2. The two result lists are merged by rank (reciprocal rank fusion).
3. Passages inside the best-matching sections are moved up.
4. A small re-ranking model compares the top passages with the query and sets the final order.

## 7. Questions and answers

1. The question is searched as above, and the best passages become the numbered evidence.
2. A language model writes an answer from that evidence only. It must cite a passage for each sentence and quote it.
3. The software then checks the answer: each citation must be in the evidence, and each quotation must appear in the passage it cites. Sentences that fail are marked.
4. Law and opinion are kept apart: what the law says comes first, and an opinion is presented as an opinion, not as law.

## 8. Where AI models are used

- **OCR** for scanned pages
- **Embeddings and re-ranking** for search
- **A language model** for writing answers to questions

Sectioning, identifying the law cited and creating links are done by rules, not by a language model.

## 9. Checks

- **Links:** every internal link is tested to see that its target exists.
- **Citations:** each link is compared with the law named in the surrounding words, and mismatches are listed for review.
- **Structure:** when the rules change, every law is parsed before and after, and any section that disappears is reviewed.
- **Lost text:** extracted text is compared with the PDF, as in section 2.

## 10. Known limits

- A law is only as current as the official copy available. Recent amendments may not be merged in yet, so check the official source before relying on a provision.
- OCR of old or poor scans can contain errors. The original PDF is the authority.
- Some complex tables are not fully captured in the searchable text.
- Rules can still attach a small number of references to the wrong law.
- An opinion reflects its facts and the law on its date.

## About the demo

The public page is a fixed copy for demonstration. It runs entirely in the browser with keyword search only, and answers a set of prepared questions. The embeddings, re-ranking and live question answering described above are not part of it.
