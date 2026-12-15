![Roleprint 1.0.0 · Idea, Creation, Review](assets/masthead.svg)

# Roleprint

A badge for showing who shaped the idea, who made the work and how it was checked. Use it in a README, a caption or a credit line.

[![Roleprint | Idea: Human only | Creation: AI with human input | Review: AI self-check + human spot-check](badges/code-review.svg)](https://github.com/jakobs95/roleprint)

**Example · CSV importer, revision 3.** The AI read through its own patch. The maintainer traced the date conversion and error handling and found that an invalid date could slip through.

## Copy a badge

1. Copy the whole Markdown template below into your document.
2. Choose your labels using the [rules](#choose-your-labels). Edit only the **first line** to match the choices listed beneath it.
3. Add a short note beneath the badge. Name the work and revision, who checked what, what they found and any limits.

<details>
<summary><strong>Copy the editable Markdown template</strong></summary>

```markdown
[![Idea: Human only][]![Creation: AI with human input][]![Review: AI self-check + human spot-check][]](https://github.com/jakobs95/roleprint)

[Idea: Human only]: https://img.shields.io/badge/Roleprint-Idea:_Human_only-426787?style=flat-square
[Idea: Human with AI help]: https://img.shields.io/badge/Roleprint-Idea:_Human_with_AI_help-426787?style=flat-square
[Idea: Human and AI jointly]: https://img.shields.io/badge/Roleprint-Idea:_Human_and_AI_jointly-426787?style=flat-square
[Idea: AI with human input]: https://img.shields.io/badge/Roleprint-Idea:_AI_with_human_input-426787?style=flat-square
[Idea: AI only]: https://img.shields.io/badge/Roleprint-Idea:_AI_only-426787?style=flat-square
[Idea: Unknown]: https://img.shields.io/badge/Roleprint-Idea:_Unknown-426787?style=flat-square
[Creation: Human only]: https://img.shields.io/badge/Creation:_Human_only-68547e?style=flat-square
[Creation: Human with AI help]: https://img.shields.io/badge/Creation:_Human_with_AI_help-68547e?style=flat-square
[Creation: Human and AI jointly]: https://img.shields.io/badge/Creation:_Human_and_AI_jointly-68547e?style=flat-square
[Creation: AI with human input]: https://img.shields.io/badge/Creation:_AI_with_human_input-68547e?style=flat-square
[Creation: AI only]: https://img.shields.io/badge/Creation:_AI_only-68547e?style=flat-square
[Creation: Unknown]: https://img.shields.io/badge/Creation:_Unknown-68547e?style=flat-square
[Review: not checked]: https://img.shields.io/badge/Review:_not_checked-795b73?style=flat-square
[Review: human looked it over]: https://img.shields.io/badge/Review:_human_looked_it_over-795b73?style=flat-square
[Review: AI self-check]: https://img.shields.io/badge/Review:_AI_self--check-795b73?style=flat-square
[Review: human spot-check]: https://img.shields.io/badge/Review:_human_spot--check-795b73?style=flat-square
[Review: human checked every part]: https://img.shields.io/badge/Review:_human_checked_every_part-795b73?style=flat-square
[Review: human checked against a reference]: https://img.shields.io/badge/Review:_human_checked_against_a_reference-795b73?style=flat-square
[Review: different AI model checked against a reference]: https://img.shields.io/badge/Review:_different_AI_model_checked_against_a_reference-795b73?style=flat-square
[Review: separate AI agent checked key parts]: https://img.shields.io/badge/Review:_separate_AI_agent_checked_key_parts-795b73?style=flat-square
[Review: human ran tests]: https://img.shields.io/badge/Review:_human_ran_tests-795b73?style=flat-square
[Review: human tried it on the intended task]: https://img.shields.io/badge/Review:_human_tried_it_on_the_intended_task-795b73?style=flat-square
[Review: human and AI together ran tests]: https://img.shields.io/badge/Review:_human_and_AI_together_ran_tests-795b73?style=flat-square
[Review: unknown]: https://img.shields.io/badge/Review:_unknown-795b73?style=flat-square
[Review: AI self-check + human spot-check]: https://img.shields.io/badge/Review:_AI_self--check_%2B_human_spot--check-795b73?style=flat-square
```

For example, change `![Creation: AI with human input][]` to `![Creation: Human only][]`. You can remove any definitions you didn’t use.

For a custom review, copy the last definition and change both the label and its image URL. In the URL, use `_` for spaces, `--` for a hyphen and `%2B` for a plus sign. Use the same readable label on the first line.

</details>

<details>
<summary>Copy the example as a single line</summary>

```markdown
[![Roleprint · Idea: Human only](https://img.shields.io/badge/Roleprint-Idea:_Human_only-426787?style=flat-square)![Creation: AI with human input](https://img.shields.io/badge/Creation:_AI_with_human_input-68547e?style=flat-square)![Review: AI self-check + human spot-check](https://img.shields.io/badge/Review:_AI_self--check_%2B_human_spot--check-795b73?style=flat-square)](https://github.com/jakobs95/roleprint)
```

</details>

[Browse ready-to-copy examples](EXAMPLES.md) · [Use plain text](#use-plain-text)

## Choose your labels

### Idea and Creation

Choose twice. **Idea** covers the concept or approach you adopted. **Creation** covers the substance of the finished work. For example, if you specified a scene and accepted the AI’s image unchanged, you might choose *Human only* for Idea and *AI only* for Creation.

| Choose | When |
| --- | --- |
| Human only | People supplied all the substantive decisions. |
| Human with AI help | People led and used limited AI suggestions or edits. |
| Human and AI jointly | People and AI both made decisions that materially shaped the result. |
| AI with human input | AI led and a person materially steered or revised the result. |
| AI only | AI supplied the substance of this part. |
| Unknown | You lack enough history to decide. |

Count contributions that made it into the work. If a cover and an essay have different histories, give each its own badge.

### Review

Describe who checked the work and what they actually did. The note explains what passed, what failed and what remains uncertain.

| What happened | Review |
| --- | --- |
| No one checked the work. | not checked |
| You don’t know whether anyone checked it. | unknown |
| The same AI looked over its own output. | AI self-check |
| A person read or viewed it for obvious problems. | human looked it over |
| A person deliberately inspected important parts. | human spot-check |
| A person examined every unit in scope. | human checked every part |
| A person compared it with an original or known answer. | human checked against a reference |
| A person ran a test suite. | human ran tests |
| A person used the work for its intended purpose. | human tried it on the intended task |
| A person and AI ran and assessed tests together. | human and AI together ran tests |

For other checks, name the reviewer and action in the same way. A separate AI agent may use the same model. Say “different AI model” only if you know the model differed. Mention in the note whether the reviewer helped make the work.

Use one phrase for a joint assessment. For separate checks, join the first two phrases in order with ` + ` and count the remaining checks with `+ N more`. For example, `Review: AI self-check + human spot-check + 2 more` summarizes four checks. Describe all four in the note, including any issues found.

## Use plain text

For print or a caption, use the same three labels and a short note.

```text
Idea: Human only | Creation: AI with human input | Review: AI self-check + human spot-check
CSV importer, revision 3. The AI read through its patch. The maintainer checked
date conversion and error handling and found that an invalid date could slip through.
```

Markdown badges use [Shields.io](https://shields.io/) for the images and link back to Roleprint. Keep that link around the full badge.

[MIT license](LICENSE) · Inspired by [Essk’s AI Contribution Level](https://github.com/Essk/ai-contribution-level)
