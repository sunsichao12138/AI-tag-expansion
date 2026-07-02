---
name: aitag-label-plan
description: Generate AI Tag / AI 标签体系方案 from clustering result webpages, grouped tag data, hot-search spreadsheets, existing tag configurations, and requirement documents. Use when the user provides a clustering result URL or page, mentions AI Tag/标签聚合/热搜内容/聚类结果/标签体系方案, or asks to produce a Markdown proposal similar to regional tag design documents with L2/L3 labels, UID support, search-demand evidence, launch recommendations, and iteration decisions.
---

# AI Tag Label Plan

## Core Workflow

1. Collect inputs:
   - Open the clustering result webpage or local HTML/URL the user provides.
   - Read any supplied requirement PDFs, Word docs, spreadsheets, screenshots, or existing Markdown proposals.
   - Ask for missing region/language only if it cannot be inferred from filenames, page content, or the user's prompt.

2. Extract evidence:
   - Capture total cluster count, UID/reference totals, large groups, micro groups, max group, and Top 20 clusters.
   - Identify existing L3/tag configuration from requirements or spreadsheets: tag text, meaning, type, region, and launch status.
   - Extract search behavior evidence: query terms, counts, regional/country/ethnicity patterns, demand volume, and content gaps.
   - Preserve exact numbers and source names. If a number is inferred, label it as inferred.

3. Build the taxonomy:
   - Use the seven L2 dimensions from the MENA reference proposal as a reference frame, not a hard constraint: `风格穿搭`, `妆容`, `发型`, `族群/外貌`, `配饰/身体装饰`, `行为互动`, and `场景`.
   - Decide the final L2 dimensions from the target region's actual clustering results. Add or rename dimensions when a region has distinctive cluster types that the seven reference dimensions do not cover well.
   - Aim for complete type coverage: groups with 3 or more UIDs should be classified whenever they carry meaningful user-facing information.
   - Exclude or downrank groups that are low-value, overly generic, or not actionable, such as `电竞椅背景`, `情感表达`, `无法分析`, `沉静状态`, `内容缺失`, and similar noise.
   - Merge semantically overlapping clusters and show the merged sources as `来源A(数量)+来源B(数量)`.
   - In every `合并来源` cell, list **all** included group names and their UID counts. Do not use `等`, `...`, `etc.`, `更多`, or any omitted-source shorthand.
   - Keep weak clusters visible when they explain demand gaps, but mark them as insufficient.
   - Calculate L2 count, included raw group count, total UID/reference count, and coverage when the source data allows it.

4. Design L3 candidate tags:
   - Rank tags by content support, search demand, distinctiveness, cultural/region relevance, and overlap with current tags.
   - Split into A/B/C levels:
     - A: stable display; strong content or strategically necessary demand.
     - B: rotation/conditional display; useful but weaker, seasonal, or dependent on supply.
     - C: reserve; culturally relevant or promising but too small/ambiguous.
   - Localize the user-facing tag words for the target market language. Include English or Chinese meaning when helpful.
   - Explain supply-demand mismatches explicitly.

5. Compare with existing tags:
   - For each existing tag, decide keep, rename, merge, replace, downrank, or remove.
   - Tie every decision to cluster support, search evidence, overlap, and product requirement constraints.

6. Write the proposal:
   - Use the Markdown structure in `references/output-template.md`.
   - Apply the decision rules in `references/decision-rules.md`.
   - Keep tables concise but evidence-rich. Prefer exact UID counts over vague adjectives.
   - End with key decision points that product/operations can act on.

## Tool Guidance

- For live or intranet clustering pages, use browser tooling when available; if the page is blocked or requires login, ask the user to open/login and continue from the visible page.
- For PDFs, spreadsheets, or documents, use the corresponding document/spreadsheet/PDF skills when available.
- For web pages with downloadable JSON/API payloads, prefer structured data over screen scraping.
- For spreadsheets, inspect sheet names first, then load only relevant sheets such as search terms, tag configs, region data, or launch lists.

## Output Requirements

- Produce a `.md` file when the user asks for a document, or provide Markdown directly when no file is requested.
- Use Chinese headings by default unless the user asks for another language.
- Use exact section numbering with no gaps.
- In section `三、L2 内容标签`, start from the seven reference dimensions but adapt the final dimension list to the target region's clusters. Do not omit meaningful regional feature types just because they do not fit the MENA reference frame.
- In L2 tables, the `合并来源` column must be lossless: every source group included in that L2 label must appear with its UID count.
- Clearly distinguish:
  - content supply from cluster/UID evidence,
  - user demand from search/query evidence,
  - product decisions from analyst recommendations.
- Do not invent UID counts, search counts, region names, or localized tag words. If localization is uncertain, mark it as needing native-language review.

## References

- Read `references/output-template.md` when generating or editing a full proposal.
- Read `references/decision-rules.md` when deciding L2/L3 grouping, launch level, or keep/remove/merge recommendations.
