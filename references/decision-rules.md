# AI Tag 标签方案决策规则

## Evidence Model

Use three evidence layers and keep them separate:

1. **Content supply**: cluster names, raw group counts, UID/reference counts, visual recognizability.
2. **User demand**: hot-search terms, query counts, regional/country/ethnicity intent, explicit product requirement priority.
3. **Product fit**: existing tag overlap, localization quality, compliance/safety, display capacity, operational ability to supplement supply.

## L2 Grouping Rules

- Start from these seven reference L2 dimensions, but do not force all regions into the same frame:
  1. `风格穿搭`: clothing, style, body presentation, sporty/sexy/elegant/homewear/fashion looks.
  2. `妆容`: makeup intensity, natural/glam/sweet looks, eye makeup, lips, beauty filter effects when tied to face makeup.
  3. `发型`: hair length, curl/straight, updo, short hair, hair accessories when the core signal is hairstyle.
  4. `族群/外貌`: ethnicity, regional appearance, gender, age impression, facial features, high-recognition cultural appearance markers.
  5. `配饰/身体装饰`: jewelry, glasses, nails, tattoos, henna, hats, traditional accessories, body decoration.
  6. `行为互动`: live interaction behavior, chatting, singing, dancing, connection/PK, gestures, self-display, talent or action signals.
  7. `场景`: home, indoor/outdoor, car, lighting, background, room type, live environment.
- Decide the actual top-level L2 dimensions from the target region's clusters. Add, split, rename, or reorder dimensions when regional characteristics require it, and explain why in the proposal when the change is material.
- Classify as many meaningful groups as possible. Groups with **3 or more UIDs** should be included in an L2 bucket unless they are noise, too generic, duplicated by a stronger group, or not useful for tag design.
- Exclude or downrank low-information groups such as `电竞椅背景`, `情感表达`, `无法分析`, `沉静状态`, `内容缺失`, overly generic mood/state labels, unrecognizable content, and background details that do not map to user search or display value.
- Merge raw clusters when they describe the same user-perceived feature, even if wording differs.
  - Example pattern: `精致妆容 + 精致浓妆 + 欧美风妆容` -> `精致妆容`.
- Treat `合并来源` as an audit trail. It must list every source group used by the L2 label with its UID count, such as `精致妆容(176)+精致浓妆(126)+欧美风妆容(10)`.
- Do not write shortened merged sources such as `佩戴头巾(62)+面纱遮面(19) 等`, `其他`, `...`, `etc.`, or any expression that hides included groups.
- Keep culturally or regionally distinctive clusters visible even if they are smaller than generic clusters.
- Put unclear or low-signal visual clusters into broader dimensions unless search demand makes them strategically important.
- Avoid L2 labels that are too generic for users to search or click, such as only `美女` or `好看`.
- Include weak action/talent clusters, such as singing or dancing, only when explaining why a tag should be removed, reserved, or supplemented through video/manual signals.

## L3 Launch Level Rules

### A Level: Stable Display

Use A level when at least one condition is true:

- Strong content supply and clear user appeal.
- Existing launched tag has solid cluster support and low overlap.
- Search demand is very high and strategically important, even if content supply is modest, as long as the tag can be populated or operated.
- Region-specific cultural marker is highly recognizable.

### B Level: Rotation Display

Use B level when:

- Content supply is moderate.
- Search demand exists but is not top priority.
- The tag complements A-level tags and improves diversity.
- The tag depends on seasonality, user segment, gender mix, or content availability.

### C Level: Reserve

Use C level when:

- Content supply is small or ambiguous.
- Demand is speculative or not supported by search data.
- The concept is culturally relevant but requires more collection, model improvement, or operations support.
- The tag is useful as a future subtag but not ready for main display.

## Keep / Remove / Merge Rules

- **Keep** an existing tag when it has content support, clear user-facing meaning, and limited overlap.
- **Rename** when content support exists but the tag wording is vague, localized poorly, or not aligned with search terms.
- **Merge** when two tags cover substantially the same creators or user intent.
- **Replace** when a generic tag can be upgraded to a more distinctive, evidence-backed tag.
- **Remove** when UID support is very low, search demand is weak, or the signal cannot be reliably detected by the current tagging pipeline.
- **Reserve instead of remove** when demand is high but the current pipeline cannot detect the signal; document the required supply or model improvement.

## Supply-Demand Gap Rules

- If search demand is high but clusters are small, call out the mismatch explicitly and recommend one of:
  - operations to recruit/mark creators,
  - richer video-frame or behavior detection,
  - manual curation,
  - future country/ethnicity subtags,
  - temporary B/C-level placement.
- If clusters are large but search demand is weak, recommend using the tag only when it improves browse diversity or covers existing product strategy.

## Localization Rules

- Use the target market language for user-facing L3 tags.
- Provide English or Chinese meaning for stakeholder readability.
- Do not invent uncertain native-language phrasing. Mark uncertain translations as `需本地语言校验`.
- Prefer terms that users would search or recognize, not literal translations of internal cluster names.

## Quality Checks

Before finalizing:

- Section numbering is continuous.
- Every A-level tag has either UID support, demand evidence, or a strategic justification.
- Every removed/merged existing tag has a clear reason.
- Important high-search terms are not ignored; if no tag is launched, explain why.
- Warnings are used for real risks such as low supply, detection limits, or compliance ambiguity.
- Counts in summary tables reconcile with detailed tables when the source data supports reconciliation.
- `合并来源` cells contain no omitted-source shorthand and preserve all group names and UID counts.
